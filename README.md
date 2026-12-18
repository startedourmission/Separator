# Toynbee PDF Viewer

인쇄용 PDF와 이미지 파일을 분판·분석·내보내기하는 웹 도구입니다. 서버 없이 브라우저 안에서 WebAssembly Ghostscript로 모든 처리를 하므로 파일이 외부로 나가지 않습니다.

## 주요 기능

- **CMYK 분판 보기**: C·M·Y·K와 별색(Spot Color) 판을 각각 켜고 끄며 확인
- **잉크량 분석**: 문서 전체의 채널별 평균 잉크량과 사용 페이지 수, 마우스 위치의 채널별 잉크 비율과 TAC(Total Area Coverage)
- **잉크량 초과 표시**: `300% 초과` / `350% 초과` 버튼을 누르면 CMYK와 모든 별색을 합친 값이 기준을 넘는 곳이 빨간색으로 표시됨
- **오버프린트 미리보기와 좌우 비교**: 오버프린트 켬/끔(녹아웃) 화면을 즉시 전환하고, 핸들을 끌어 좌우로 비교
- **표지 계산기**: 첫 페이지 재단선으로 책등·표지·날개 폭과 펼침면 크기를 자동 계산, 수동 입력도 가능
- **분석 도구**: 드래그한 영역의 OCR과 바코드/QR 판독, 반전되거나 대비가 낮은 코드는 경고
- **내보내기**
  - 재단 크기(TrimBox)로 자른 PDF: 현재 페이지, 전체, 쪽수 지정
  - 재단선 없는 펼침면 이미지
  - 내지 PNG 일괄 내려받기(ZIP, 파일 기준 쪽번호 지정 가능)
  - 홍보용 이미지: 평면 표지 또는 3D 북 목업(그림자 포함), JPG/PDF
- **워터마크**: 여러 텍스트를 넣은 PDF를 각각 만들어 ZIP으로 저장(한글 지원)
- **보기**: 한 페이지/두 페이지 보기, 트랙패드·휠 줌, 페이지 목록 팝업(페이지순/사용률순), 표시 쪽번호 오프셋
- **입력**: PDF, PNG/JPG/WebP를 파일 선택, 끌어서 놓기, 붙여넣기로 열기

## 실행 방법

1. 의존성 설치:
   ```bash
   npm install
   ```
2. 로컬 서버 실행:
   ```bash
   npm start
   ```
3. 웹 브라우저에서 `localhost:5000` (또는 지정된 포트) 접속

정적 파일만 서빙하면 되므로 별도 백엔드는 없습니다.

## 구조

| 파일 | 역할 |
| --- | --- |
| `main.js` | 진입점. 뷰어와 선택 도구 생성 |
| `PDFSeparationViewer.js` | 문서 로드, 스캔, 잉크량 집계, 재단선 감지, 표지 계산, 내보내기, 워터마크 등 대부분의 기능 |
| `VirtualScrollManager.js` | 가상 스크롤, 페이지 렌더 큐, 화면용 캔버스 관리 |
| `ghostscript-worker.js` | Web Worker 안에서 Ghostscript WASM 실행(`gs.js`, `gs.wasm`) |
| `worker-pool.js` | 워커 여러 개를 띄워 작업 분배, 우선순위 큐, 청크 스트리밍 |
| `page-render-cache.js` | 설정별 원본 잉크판 LRU 캐시(512 MiB) |
| `separation-gpu.js` | WebGL 분판 합성과 ICC LUT 색 변환 |
| `separation-renderer.js` | CPU 분판 합성(GPU 대체 경로) |
| `color-profile.js` | LittleCMS로 Japan Color 2001 Coated → sRGB 변환, GPU용 LUT 생성 |
| `pdf-render-preparation.js` | 렌더링 전 PDF 사본 보정(K100 녹아웃 그룹 우회) |
| `spot-color.js`, `constants.js` | 별색 대체 CMYK 파싱, 이름 기반 별색 RGB 표(DIC 등) |
| `render-settings.js` | 오버프린트 Ghostscript 인자 |
| `OverprintComparison.js` | 오버프린트 좌우 비교 |
| `SelectionManager.js` | 드래그 영역 OCR과 바코드 판독 |
| `BookMockupGenerator.js` | 3D 북 목업 렌더링 |

## 구현 방식

### 1. 렌더링: Ghostscript WASM + 워커 풀

- PDF는 pdf.js가 아니라 **Ghostscript(WASM)** 로 렌더합니다. pdf.js는 RGB로만 그리기 때문에 실제 잉크판을 얻을 수 없어서입니다. pdf.js는 메타데이터(MediaBox/TrimBox)와 벡터 경로 분석에만 씁니다.
- `gs.wasm`(약 16 MB)은 워커마다 **한 번만 컴파일해 캐시**하고, 작업마다 인스턴스만 새로 만듭니다.
- `WorkerPool`은 워커 여러 개를 띄웁니다. PDF 바이트는 문서가 바뀔 때 `setPDF` 메시지로 워커마다 한 번만 보내고, 이후 작업 메시지에는 싣지 않습니다. 워커가 죽으면 다시 만들고 PDF를 다시 보냅니다.
- 화면에 보이는 페이지의 렌더는 `priority` 플래그로 큐 맨 앞에 끼워 넣어, 백그라운드 스캔 뒤에 줄 서지 않게 합니다. 새 스캔이 시작되면 아직 시작하지 않은 이전 스캔 청크는 취소합니다.
- 결과 버퍼는 Transferable로 넘겨 페이지당 수십 MB의 복사를 피합니다.

사용하는 Ghostscript 장치:

| 장치 | 용도 |
| --- | --- |
| `tiffsep` | 분판. C/M/Y/K와 별색(최대 10개)을 판별 8비트 TIFF로 출력, `-dPrintSpotCMYK`로 별색의 대체 CMYK를 함께 받음 |
| `tiff32nc` | 별색이 없는 문서의 CMYK 렌더와 스캔 |
| `pngalpha` / `png16m` | 이미지 내보내기(RGB). 내보내기는 종이 영역을 흰색으로 칠해 JPG에서 검게 나오지 않게 함 |
| `nullpage` | 페이지 수 계산(pdf-lib 실패 시 대체) |

### 2. 별색 처리

- 문서를 열면 먼저 별색 유무를 확인합니다(프로브). 별색이 있으면 처음부터 `tiffsep`으로 스캔해, 별색이 분리된 깨끗한 CMYK와 별색 채널을 한 번에 얻습니다.
- 별색 판 파일명은 `%XX` 인코딩이나 EUC-KR일 수 있어 디코딩해서 이름을 복원합니다.
- 별색의 화면 표시색은 **PDF의 Separation/DeviceN 대체 CMYK**(Ghostscript 로그의 `%%SeparationColor`)를 우선 씁니다. 이 값이 없을 때만 `constants.js`의 이름 기반 RGB 표(Pantone, DIC 일부)로 곱셈 합성합니다.
- 별색은 대체 CMYK를 프로세스 잉크에 더한 뒤 ICC 변환합니다(tiffsep의 대체 잉크 모델과 같음). 특수 잉크나 비선형 tint transform의 실제 인쇄 결과까지 보장하지는 않습니다.

### 3. 화면 색: ICC 변환과 GPU 합성

- `JapanColor2001Coated.icc` → sRGB를 LittleCMS(`vendor/lcms`, WASM)로 변환합니다. 상대적 색도계 + 검정점 보정을 쓰고, 용지색 시뮬레이션은 하지 않습니다. 화면 출력 프로파일은 이 파일로 고정이며, PDF의 OutputIntent를 따라 바꾸지 않습니다.
- Ghostscript 렌더에도 같은 프로파일을 CMYK 입력 프로파일로 설치해 판 출력과 화면 변환이 일치하게 합니다.
- **GPU 경로**: 실제 ICC에서 뽑은 33⁴ 격자(C·M·Y·K)를 텍스처로 올리고, 셰이더에서 선형 광량 공간으로 보간합니다. 색역 밖 값은 보간 전에 자르지 않습니다(sRGB 경계에서 생기는 오차 방지). 분판 켬/끔, 별색 합성, 잉크량 초과 표시도 셰이더에서 처리합니다.
- **CPU 경로**: GPU를 못 쓰거나 컨텍스트가 손실되면 같은 ICC 변환을 65,536픽셀 블록 단위로 수행합니다.
- 원본 잉크판은 텍스처로 유지하므로 분판 토글 때 Ghostscript를 다시 돌리지 않습니다. GPU 소스 캐시는 256 MiB 한도이고, 숨겨진 화면의 임시 업로드가 보이는 화면 캐시를 밀어내지 않게 합니다.

### 4. 오버프린트

- 오버프린트 켬은 분판 장치에 `-dOverprint=/enable`, RGB 출력에 `/simulate`를 줍니다. 끔은 `/disable`을 명시해야 Ghostscript 기본값이 적용되지 않습니다.
- 보이는 페이지는 녹아웃·오버프린트 두 버전을 미리 준비하고, 체크박스 전환은 완성된 두 캔버스의 역할만 바꿉니다. 좌우 비교 핸들은 CSS 클리핑만 바꾸므로 드래그 중 렌더가 없습니다. 비교 모드가 꺼져 있으면 반대쪽 화면 갱신은 유휴 시간으로 미룹니다.
- **K100 녹아웃 그룹 우회**(`pdf-render-preparation.js`): Ghostscript는 격리된 녹아웃 투명 그룹 안의 오버프린트 K100에 가짜 CMY를 칠합니다. 그룹의 콘텐츠 스트림을 제한된 검증기로 읽어, 내부가 모두 불투명한 K100 벡터 경로일 때만 렌더링용 사본에서 녹아웃 플래그를 뺍니다. 알 수 없는 연산자, 다른 색, 반투명, 이미지, 텍스트가 있으면 건드리지 않습니다. 원본 PDF와 격리·오버프린트 설정은 그대로 둡니다.

### 5. 잉크량 집계(백그라운드 스캔)

- 문서를 열면 전체 페이지를 **72 DPI**로 스캔합니다. Ghostscript 한 번에 8쪽씩(청크) 렌더하고, 결과는 페이지 단위로 스트리밍됩니다.
- 페이지마다 채널 값(0~255)을 모두 더해 **평균 잉크량**을 구합니다. 작은 로고나 가는 선은 평균으로는 0에 가까워지므로, 잉크 5% 이상 찍힌 픽셀 수도 따로 세서 사용 페이지 판정과 미세 잉크 검출에 씁니다.
- TrimBox 바깥에 여백이 있으면 재단면 안쪽만 따로 집계해, `재단선 영역 제외` 옵션에서 재단선 마크의 레지스트레이션 색을 빼고 계산합니다.
- `주석 제외` 옵션은 `-dShowAnnots=false -dPrinted=false`로 렌더합니다. 옵션 조합마다 집계 결과를 따로 보관하고, 스캔 도중 옵션을 바꿔도 늦게 도착한 결과가 다른 조합에 섞이지 않게 합니다.
- 마우스 위치 잉크량과 TAC는 화면에 보이는 페이지의 원본 DPI 잉크판에서 바로 읽습니다.

### 6. 재단선 감지와 표지 계산

1. **이미지 기반**: 분석용 캔버스 위쪽 50px에서 열마다 어두운 픽셀을 세어 세로 트림마크 후보를 찾습니다. 폭 10px을 넘는 덩어리는 버려, 검은 배경이 가짜 마크로 잡히지 않게 합니다.
2. **벡터 기반 보정/대체**: pdf.js로 페이지의 세로 선분을 뽑아, TrimBox 모서리 여백에 있는 3~15pt 길이의 짧은 선을 x좌표로 묶습니다. 3개 이상 모인 묶음이 4개 이상이면 트림마크로 봅니다. 배경에 묻힌 마크도 이 단계에서 잡힙니다.
3. 마크가 6개면 날개·표지·책등·표지·날개, 4개면 표지·책등·표지로 보고 간격을 mm로 바꿔 계산합니다. 높이는 TrimBox 높이를 씁니다. 마크를 못 찾으면 TrimBox 크기만 표시합니다.

### 7. 화면 표시와 캐시

- `VirtualScrollManager`는 IntersectionObserver로 보이는 페이지와 앞뒤 2쪽만 렌더하고, 멀리 벗어난 페이지는 캔버스를 해제합니다.
- 화면용 캔버스는 표시 배율과 기기 픽셀 비율에 맞추고, 확대하면 필요할 때 원본 분판에서 다시 그립니다. 잉크량, OCR/바코드, 재단선 분석은 원본 DPI를 씁니다.
- `PageRenderCache`는 설정별 원본 잉크판을 512 MiB 한도의 LRU로 보관하고, 같은 페이지를 동시에 요청하면 Ghostscript는 한 번만 실행합니다. 문서나 화질을 바꾸면 비웁니다.

### 8. 분석 도구

- **OCR**: Tesseract.js로 드래그 영역을 인식합니다.
- **바코드/QR**: ZXing으로 원본, 확대·여백 추가, 회전(세로 바코드), 이진화, 반전 등 전처리를 바꿔 가며 재시도합니다. 반전 단계에서만 읽히면 "반전 인쇄", 이진화 단계에서만 읽히면 "저대비"로 경고합니다. 실물 스캐너에서 실패할 가능성이 있다는 뜻입니다.

### 9. 내보내기

- **재단 PDF**: pdf-lib로 페이지를 복사한 뒤 CropBox/MediaBox를 TrimBox로 바꿉니다. 벡터는 그대로 유지됩니다. TrimBox가 없는 페이지는 빼고 알려줍니다.
- **이미지(펼침면, 내지 PNG, 홍보용)**: 지정한 DPI로 Ghostscript가 따로 렌더합니다(화면 캔버스를 재사용하지 않음). 화면과 같은 Japan Color 프로파일로 색을 맞추고, TrimBox가 있으면 재단 영역만 자릅니다. 여러 장은 JSZip으로 묶습니다.
- **3D 북 목업**: 표지와 책등을 세로 띠로 나눠 원근 보정 보간으로 면별 워프를 합니다(망원 카메라 기준이라 왜곡이 적음). 워프 전에 목표 높이로 한 번만 축소하고, 캔버스 크기에 상한을 둬 600 DPI 소스에서도 그리기가 실패하지 않게 합니다. Safari는 캔버스 `filter`를 지원하지 않아 `source-atop` 합성으로 책등 음영과 그림자를 대신 그립니다.
- **워터마크**: pdf-lib + fontkit으로 `fonts/NotoSansKR-Regular.otf`를 임베드해 한글 워터마크가 Acrobat에서도 깨지지 않게 합니다.

## 검증

- `npm test`: 별색 합성, 분판 토글, 중복 렌더 방지, 메모리 제한 캐시, PDF 렌더 준비(K100 우회)의 회귀 테스트. 독립 Pillow/ImageCms 기준 패치로 ICC 변환을, PDF 별색 대체값도 검증합니다.
- `npm run test:browser`: Playwright Chromium에서 실제 WASM 렌더링, 오버프린트 켬/끔, 잉크량과 RGB 출력, GPU 색 오차, CPU 대체 경로, 분판 클릭, 원본 분석 해상도를 확인합니다. 먼저 `npx playwright install chromium`을 실행하거나 `BROWSER_EXECUTABLE`로 실행 파일 경로를 지정합니다. 사이트가 쓰는 CDN 라이브러리를 읽을 수 있어야 합니다.
- 루트에 `higs_cover.pdf`가 있으면 보고된 세 누락 영역도 검증합니다. 결과는 `_docs/overprint-verification/`에 저장합니다.
- `OVERPRINT_REGRESSION_PDF=/path/to/0916.pdf npm run test:browser`로 0916 수정 표지의 2페이지 CMY 오류도 검증합니다. 합성한 최소 재현 PDF는 이 파일 없이도 항상 검사합니다.
- Acrobat과 색을 비교할 때는 시뮬레이션 프로파일과 용지색/검정 잉크 설정도 맞춰야 합니다.

## 구현 예정

- **DIC 별색 표 보강**: 문서에 대체 CMYK가 없을 때 쓰는 이름 기반 RGB 표에 DIC 번호 추가 (DIC 285, 717, 2193, 2228, 2925, 3534, 3538, 3556 등)

## 기술 사양

- **렌더링**: Ghostscript WASM(`@jspawn/ghostscript-wasm`), Web Worker 풀
- **색 관리**: LittleCMS WASM, Japan Color 2001 Coated ICC, WebGL
- **PDF**: pdf.js(메타데이터·벡터 분석), pdf-lib + fontkit(자르기, 워터마크)
- **분석**: Tesseract.js(OCR), ZXing(바코드/QR)
- **기타**: JSZip, UTIF(TIFF 디코딩), 가상 스크롤
