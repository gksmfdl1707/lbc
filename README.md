
# 이병철의 포트폴리오

## BNFaceSDK
### Cross-Platform Face Recognition SDK & Visual Tester

> **Windows / Linux 크로스 플랫폼 C/C++ 얼굴인식 통합 SDK**  
> 얼굴 검출(Detect) · 위변조 판별(Liveness) · 특징 추출 및 1:1 비교(Feature) · HW 라이선스/모델 보호 · C#(.NET) 마샬링 · Win32/GDI+ 시각화 테스터

---

| 항목           | 내용                                                                                           |
| :----------- | :------------------------------------------------------------------------------------------- |
| **작성자**      | 이병철 (Senior System & Software Engineer)                                                      |
| **연락처**      | `gksmfdl1707@gmail.com` / `010-2685-1872`                                                    |
| **지원 플랫폼**   | Windows (x64, DLL) / Linux (x64, Shared Object `.so`)                                        |
| **핵심 기술 스택** | `C`, `C++`, `C# (.NET P/Invoke)`, `NCNN`, `OpenCV 4.5.1`, `Win32 API`, `GDI+`, `RC4`, `zlib` |

### 프로젝트 요약 (Executive Summary)
경량 딥러닝 추론 프레임워크(**NCNN**) 기반의 얼굴 검출·위변조 판별·특징 추출 엔진을 **단일 C/C++ Facade SDK(`BNFaceSDK`)**로 통합 설계하고, Windows와 Linux 양쪽 환경에서 동작하도록 구현한 프로젝트입니다.

단순한 데모 앱 수준을 넘어 실제 현장 배포를 전제로 **멀티 채널 API 설계, 하드웨어 바인딩 라이선스 및 모델 파일 보호, C#(.NET) 마샬링 래퍼(`BNFaceSDKNet`), OpenCV 비의존 Win32/GDI+ 시각화 테스터(`TestApp_GUI`), FAR/FRR 검증 도구**까지 End-to-End로 구성했습니다.

## 1. System Architecture

### 전체 계층 구조 (4-Layer Architecture)
```mermaid
flowchart TB
    subgraph APP["Application Layer"]
        direction LR
        GUI["TestApp_GUI (Win32 / GDI+, OpenCV-free)"]
        CLI["TestApp (Windows / Linux CLI, OpenCV)"]
        CS["C# WinForms / FAR_FRR_Tool"]
    end

    subgraph FACADE["SDK Facade & Security Layer (BNFaceSDK.dll / libBNFaceSDK.so)"]
        direction LR
        API["통합 C API (BNFaceSDK.h, 멀티 채널)"]
        SEC["RC4 라이선스 검증 (기간제 / HW 바인딩)"]
        MOD["model.bb 온디맨드 압축 해제 및 로드 후 삭제"]
    end

    subgraph CORE["Core Engine Modules"]
        direction LR
        DET["DetectAPI (얼굴 검출 · 랜드마크 · 3축 자세)"]
        LIV["LivenessAPI (위변조 판별 · Live/Fake)"]
        FEA["FeatureAPI (얼굴 정렬 · 2,560B 특징 · 1:1 비교)"]
    end

    subgraph ENGINE["Inference Engine Layer"]
        NCNN["Tencent NCNN (CPU / Edge 경량 신경망 추론)"]
    end

    GUI --> API
    CLI --> API
    CS -->|"P/Invoke (BNFaceSDKNet.dll)"| API
    API --- SEC
    API --- MOD
    API --> DET
    API --> LIV
    API --> FEA
    DET --> NCNN
    LIV --> NCNN
    FEA --> NCNN
```

### 주요 모듈 구성
| 모듈명               | 산출물 (Win / Linux)                        | 주요 역할                                              |
| :---------------- | :--------------------------------------- | :------------------------------------------------- |
| **DetectAPI**     | `BNDetect.dll` / `libTHFaceImage.so`     | 다중 얼굴 검출, 눈·코·입 랜드마크 추출, Yaw/Pitch/Roll 자세 및 품질 산출 |
| **LivenessAPI**   | `BNLiveness.dll` / `libTHFaceLive.so`    | 단일 이미지 기반 위변조 판별(Live vs Fake) 및 스코어(0.0~1.0) 반환   |
| **FeatureAPI**    | `BNFeature.dll` / `libTHFeature.so`      | 얼굴 영역 정렬 후 2,560-byte 특징 벡터 추출 및 1:1 코사인 유사도 비교    |
| **BFaceSDK**      | `BNFaceSDK.dll` / `libBNFaceSDK.so`      | 3개 엔진을 단일 헤더(`BNFaceSDK.h`)로 통합, 라이선스 및 모델 보호 처리   |
| **BFaceSDKNet**   | `BNFaceSDKNet.dll`                       | C#/.NET 환경에서 네이티브 SDK를 호출하기 위한 P/Invoke 마샬링 래퍼     |
| **License Tools** | `GetLicenseCode` / `CreateLicense`       | 대상 PC의 하드웨어 정보 수집 및 개발용/배포용 라이선스 파일 생성             |
| **Test & Verify** | `TestApp`, `TestApp_GUI`, `FAR_FRR_Tool` | CLI/GUI 기능 검증 및 오인식률(FAR)·오거부율(FRR) 정량 평가          |

### Cross-Platform 설계 (Windows vs Linux)
| 구분 | Windows 구현 | Linux 구현 |
| :--- | :--- | :--- |
| **빌드 시스템** | Visual Studio Solution (`.sln` / `.vcxproj`, x64 DLL) | Shell Build Script (`g++ -shared -fPIC`, `.so`) |
| **HW 식별자** | `GetIpAddrTable`(MAC) + `GetSystemInfo`(CPU) + `wmic` UUID | `ioctl(SIOCGIFHWADDR)`(MAC) + `/proc/cpuinfo` |
| **암호화 모듈** | Windows CryptoAPI (`wincrypt.h`, MD5 + RC4) | 자체 포팅 RC4 모듈 (`rc4.cpp`, `rc4.h`) |
| **테스트 환경** | `TestApp` (CLI) + `TestApp_GUI` (Win32/GDI+) | `TestApp` (CLI, `build.sh` / `run.sh`) |

<div class="page-break"></div>

## 2. Core Technical Implementation

### 1) 단일 Facade C API 및 멀티 채널 파이프라인 (`BNFaceSDK.h`)
하위 엔진(`Detect`, `Liveness`, `Feature`)의 내부 구현과 NCNN 의존성을 완전히 은닉하고, 외부 연동 시 ABI 호환성이 높은 C 스타일 인터페이스로 통합했습니다. 또한 `nChannelCount` / `nChannelID` 파라미터를 통해 다채널 카메라 동시 처리를 염두에 둔 구조로 설계했습니다.

```mermaid
flowchart TD
    SET["BNSetDir"] --> INIT["BNCreate* (라이선스 검증 · 모델 로드)"]
    INIT --> DET["BNDetectFace (영역 · 랜드마크 · 각도)"]
    DET --> LIV["BNCheckLiveness (Live/Fake 판별)"]
    DET --> EXT["BNExtract (2,560B 특징 추출)"]
    EXT --> CMP["BNCompare (1:1 유사도 비교)"]
    LIV --> REL["BNRelease* (리소스 해제)"]
    CMP --> REL
```

### 2) 상용 배포를 고려한 라이선스 & AI 모델 자산 보호
- **이원화된 라이선스 체계 (`CreateLicense` / `GetLicenseCode`)**
  - **Type 0 (개발/평가용)**: 만료일(`yyyyMMdd`) 기반 기간 제한 검증.
  - **Type 1 (현장 배포용)**: 대상 장비의 **MAC 주소 + CPU 코어 수 + 시스템 UUID**를 조합해 특정 장비에서만 동작하도록 하드웨어 바인딩.
  - 난수 패딩(20바이트) + 체크섬 규칙(`R10`) + **RC4 암호화**를 적용해 `license_file.dat` 위변조 방지.
- **AI 모델 파일 보호 (On-Demand Unpack & Wipe)**
  - NCNN 모델 파일(`.bin`, `.proto`, `.mean`)을 단일 아카이브(`model.bb`)로 패키징.
  - SDK 초기화(`BNCreate*`) 시점에만 필요한 모델 파일을 숨김(`FILE_ATTRIBUTE_HIDDEN`) 속성으로 임시 해제해 메모리에 적재한 뒤, **로드 완료 즉시 디스크에서 삭제(`DeleteFile`)**하여 모델 파일 직접 유출을 최소화.

### 3) 이기종 언어 연동을 위한 C#(.NET) P/Invoke 마샬링 (`BFaceSDKNet`)
C++ 네이티브 SDK를 Windows C# 애플리케이션(WinForms/WPF)에서 바로 활용할 수 있도록 `BNFaceSDKNet.dll` 래퍼를 구현했습니다.
- `[StructLayout(LayoutKind.Sequential)]` 및 `[MarshalAs(UnmanagedType.ByValArray, SizeConst = 512)]`를 사용해 C/C++ 구조체(`BNFacePos`, `BNFaceAngle`)와 메모리 레이아웃을 1:1 일치.
- `Marshal.AllocHGlobal` / `PtrToStructure` / `FreeHGlobal` 기반의 명시적 Unmanaged 메모리 제어로 다중 얼굴 배열 및 2,560-byte 특징 버퍼를 안전하게 전달.

<div class="page-break"></div>

## 3. Visual Tester (`TestApp_GUI`) & Execution Results

SDK의 3대 핵심 기능을 비개발자나 평가자도 직관적으로 검증할 수 있도록 Windows용 시각화 테스터(`TestApp_GUI`)를 별도 제작하고, Windows 환경에서 `TestApp`(CLI)과 `TestApp_GUI` 모두 빌드 및 정상 동작을 확인했습니다.

### `TestApp_GUI` 주요 구현 포인트
- **OpenCV 런타임 의존성 제거 (순수 Win32 + GDI+)**:
  - Debug/Release 빌드 간 OpenCV DLL 충돌과 한글(Unicode) 파일 경로 문제를 원천 차단하기 위해 GDI+ `Bitmap::LockBits(PixelFormat24bppRGB)`로 이미지를 직접 디코딩하여 SDK 입력용 Tightly-Packed BGR 버퍼와 렌더링용 BGRA 버퍼를 생성.
- **깜빡임 없는 시각화 렌더링**:
  - `WM_ERASEBKGND` 억제 + 메모리 DC(`CreateCompatibleDC`/`BitBlt`) 더블 버퍼링과 Anti-Aliasing 적용.
  - 얼굴 바운딩 박스(코너 브래킷), 눈·코·입 랜드마크, Live/Fake 게이지 바, 1:1 유사도 프로그레스 바를 실시간 렌더링.
- **편의성 및 계측 기능**:
  - 이미지 파일 Drag & Drop(`WM_DROPFILES`), 샘플 이미지 자동 스캔, `std::chrono::high_resolution_clock` 기반 ms 단위 추론 시간 측정.

---

### 실행 화면 캡처 *(Windows x64 Release 빌드 실측)*

#### 1) 얼굴 검출 모드 (Face Detect)
- `web.jpg` (678×451) 기준 **5명 동시 검출 / 처리시간 43.2 ms** — 얼굴 영역, 눈·코·입 랜드마크, 3축 각도(Yaw/Pitch/Roll), 신뢰도(최대 0.9900) 실시간 표시

![TestApp_GUI 얼굴 검출 화면](./images/gui_detect.png)

<div class="page-break"></div>

#### 2) 위변조 판별 모드 (Liveness) — 실제 얼굴(LIVE) vs 인쇄 사진(FAKE) 비교
- **실제 얼굴 (`2.jpg`, 2190×2919)**: Detect + Liveness **199.9 ms** — `LIVE FACE (실제)` 판정, **Score 0.9613 (96.1%)** *(기준값 0.50)*

![TestApp_GUI 위변조 판별 - LIVE](./images/gui_liveness_live.png)

- **위변조 사진 (`3.jpg`, 3840×2160, 인쇄물 스푸핑)**: Detect + Liveness **135.8 ms** — `FAKE FACE (위변조)` 판정, **Score 0.4394 (43.9%)** *(기준값 0.50 미만 적색 경고)*

![TestApp_GUI 위변조 판별 - FAKE](./images/gui_liveness_fake.png)

<div class="page-break"></div>

#### 3) 1:1 얼굴 비교 모드 (Compare)
- `b-1.jpg` (960×721, 103.7 ms) vs `b-2.jpg` (2190×2919, 166.9 ms) — 벡터 비교 **< 0.01 ms**, **유사도 0.8063 (80.6%)** 동일 인물 판정

![TestApp_GUI 1:1 얼굴 비교 화면](./images/gui_compare.png)

<div class="page-break"></div>

## 4. Troubleshooting & Engineering Decisions

### 1) `TestApp_GUI`의 OpenCV 의존성 제거 및 Unicode 경로 대응
- **문제 상황**: CLI `TestApp`은 `cv::imread`를 사용했으나, GUI 환경에서 Debug/Release CRT 불일치로 인한 OpenCV 링크 오류 및 Windows 한글(Unicode) 경로 이미지 로드 실패 이슈가 발생.
- **해결 방안**: GDI+ `Bitmap`과 `LockBits`를 사용해 24bpp BGR 버퍼를 직접 추출하고 Stride 패딩을 제거해 `BNDetectFace`에 전달하도록 구현.
- **결과**: `TestApp_GUI`에서 OpenCV DLL 의존성을 제거하고, Unicode 경로·Drag & Drop·고품질 리사이징 렌더링을 안정적으로 확보.

### 2) Windows / Linux 간 이기종 환경 차이 추상화
- **문제 상황**: 라이선스 검증에 필요한 MAC 주소, CPU 정보, 암호화 API가 Windows(Win32/CryptoAPI)와 Linux(POSIX socket/ioctl, `/proc/cpuinfo`)에서 상이함.
- **해결 방안**: 상위 API 헤더(`BNFaceSDK.h`)는 OS에 무관하게 동일하게 유지하고, 내부 구현부에서 플랫폼별 시스템 호출과 자체 RC4 모듈(`rc4.cpp`)을 분리 적용.
- **결과**: 동일한 호출 흐름으로 Windows(`TestApp`)와 Linux(`TestApp`) 양쪽에서 일관된 SDK 연동 구조 확보.

### 3) C++ 네이티브 엔진과 C#(.NET) 간 구조체 마샬링
- **문제 상황**: `BNFacePos` 구조체 내부의 고정 길이 배열(`BYTE pFacialData[512]`)과 다중 얼굴 결과 배열을 C#으로 안전하게 전달해야 함.
- **해결 방안**: `StructLayout(LayoutKind.Sequential)`과 `UnmanagedType.ByValArray`로 메모리 오프셋을 맞추고, `IntPtr` 오프셋 순회 후 `Marshal.FreeHGlobal`로 즉시 해제.
- **결과**: C# WinForms 환경에서도 별도 C++/CLI 없이 순수 P/Invoke만으로 네이티브 얼굴인식 엔진 연동 완료.

---

## 5. Verification & Future Improvements

### 검증 현황 (Windows x64 Release 실측 결과)
| 테스트 항목                   | 입력 이미지 (해상도)           |        처리 시간         | 검증 결과                                                        |
| :----------------------- | :--------------------- | :------------------: | :----------------------------------------------------------- |
| **다중 얼굴 검출 (Detect)**    | `web.jpg` (678×451)    |     **43.2 ms**      | 5명 동시 검출, 랜드마크 및 3축 각도 산출 (최대 신뢰도 0.9900)                    |
| **위변조 판별 — 실제 (LIVE)**   | `2.jpg` (2190×2919)    |     **199.9 ms**     | `LIVE FACE` 판정 — Score **0.9613 (96.1%)** *(Threshold 0.50)* |
| **위변조 판별 — 인쇄물 (FAKE)**  | `3.jpg` (3840×2160)    |     **135.8 ms**     | `FAKE FACE` 판정 — Score **0.4394 (43.9%)** *(스푸핑 차단)*         |
| **특징 추출 (Extract)**      | `b-1.jpg` / `b-2.jpg`  | **103.7 / 166.9 ms** | 2,560-byte 특징 벡터 정상 추출 (고해상도 2190×2919 포함)                   |
| **1:1 유사도 비교 (Compare)** | `b-1.jpg` vs `b-2.jpg` |    **< 0.01 ms**     | 유사도 **0.8063 (80.6%)** — 동일 인물 판정 *(Threshold 0.60)*         |

### 정확도 평가 도구 (`FAR_FRR_Tool`) 실측 검증
- **MFC 멀티스레드 기반 대량 정량 평가 도구**: Gallery / Probe 이미지셋에 대해 특징 추출(`Feature Extraction`)과 N×N 교차 검증(`Verify`)을 자동 수행하고, Threshold 구간별 **FAR(오인식률), FRR(오거부율), FMR, FNMR, FTE, FTA** 지표를 산출 및 Excel 리포트로 출력.
- **실측 예시**: Gallery 20명 × Probe 20명 (총 400회 교차 비교, Threshold `0.30 ~ 0.90` 구간) — **총 소요 시간 5.38s**, 에러 0건, 동일 인물(`000000000009`) 유사도 **0.9641** 확인.

![FAR_FRR_Tool 정확도 평가 실행 화면](./images/gui_far_frr.png)
