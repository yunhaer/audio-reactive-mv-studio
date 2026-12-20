# 🎬 BEAT FRAME — 오디오 반응형 가사 MV·쇼츠 스튜디오 (yunhaer.com 무료 웹도구)

**배포 예정 주소: <https://yunhaer.com/audio-reactive-mv-studio/>** (GitHub Pages, `main` 브랜치 루트)

**업로드 0바이트 · API 키 없음 · 외부 요청 0건 · 100% 브라우저 로컬 처리.**
음원(MP3·WAV·M4A·OGG)과 커버 이미지, 가사(LRC·SRT·일반 텍스트)만 넣으면 오디오에 반응하는 **16:9 롱폼 · 9:16 쇼츠 MV**를 브라우저 안에서 직접 렌더링해 오디오가 포함된 **WebM 영상**으로 저장하고, 현재 프레임을 **고해상도 PNG 썸네일**(1280×720 / 1080×1920)로도 내려받는 순수 정적 웹사이트입니다.

```
audio-reactive-mv-studio/
├── index.html      ← 스튜디오(미리보기 캔버스·컨트롤 독·타임라인·렌더 패널) + 사용법·주의사항·FAQ·면책 (한 파일, 외부 의존성 0개)
├── privacy.html    ← 개인정보처리방침
├── og-image.png    ← SNS 공유 썸네일 (1200×630)
├── robots.txt      ← 크롤링 허용 + sitemap 위치
├── sitemap.xml     ← 색인용 사이트맵
└── README.md       ← 이 문서
```

## 1. UI 콘셉트 — "BEAT FRAME STUDIO"

방송·MV 편집기 느낌의 **다크 스튜디오**가 기본이며, 상단 토글과 `html[data-theme="light"]`로 라이트 모드를 지원합니다.

- **3분할 스튜디오 그리드**: 좌측 소스 독(음원·커버·곡 정보·가사) / 중앙 실시간 미리보기 캔버스 + 재생 바 / 우측 스타일·내보내기 독. 1180px 이하에서는 **미리보기 → 컨트롤 독** 순서의 상·하 배치로 자동 전환됩니다.
- **스테이지**: 16:9 ↔ 9:16 비율 전환, 해상도 선택(HD / Full HD), 모드 배지(`BEAT FRAME 모드` / `LYRIC MV 모드`), WebCodecs 지원 배지.
- **재생 바(트랜스포트)**: 재생·일시정지, 현재 시간, 시크 슬라이더, 전체 길이, 실시간 `AnalyserNode` 스펙트럼 미터.
- **모바일 최우선**: 390×844 / 360px 다크·라이트 가로 넘침 0건, 터치 조작용 큰 버튼·슬라이더.
- **정적 섹션**: 3단계 사용법, 핵심 주의사항 4개, FAQ 8문항(`<details><summary>` ↔ `FAQPage` JSON-LD 일치), `#tool-disclaimer` 면책·공식 출처, 푸터 — JS 없이도 그대로 표시됩니다.

## 2. 입력 (0업로드)

| 항목 | 내용 |
|---|---|
| 음원 | `.MP3` / `.WAV` / `.M4A` / `.OGG` 드래그&amp;드롭·파일 선택 (150MB 이하). `OfflineAudioContext.decodeAudioData`로 48kHz 디코딩 |
| 내장 데모 트랙 | **10초 합성 트랙** (`Neon Pulse`): 120BPM 킥·스네어·하이햇 + Am–F–C–G 코드 + 펜타토닉 멜로디를 JavaScript로 직접 합성해 클릭 한 번으로 즉시 체험 |
| 커버 이미지 | 선택 업로드. 미업로드 시 절차적 그라디언트·오디오 반응 배경 자동 생성. **줌(Ken Burns) / 블러 / 어둡기** 슬라이더 |
| 곡 정보 | 제목 · 아티스트명 (데모 로드 시 자동 입력, 이후 직접 수정 가능) |
| 가사 | `.LRC`(`[00:12.34]`) / `.SRT`(`00:00:01,000 --> 00:00:03,500`) / 일반 텍스트 자동 판별. 일반 텍스트는 **곡 길이에 균등 배분**. 비워 두면 **`BEAT FRAME` 비주얼라이저 전용 모드** 자동 전환 |

## 3. 화면 비율 · 비주얼 · 타이포그래피

- **비율**: `16:9` (HD 1280×720 / Full HD 1920×1080, 유튜브 롱폼) · `9:16` (HD 720×1280 / Full HD 1080×1920, 쇼츠·릴스). 비율을 바꾸면 레이아웃·비주얼라이저 초점·제목 정렬이 자동 재배치됩니다(9:16 기본 Full HD, 16:9 기본 HD).
- **오디오 반응형 비주얼라이저 다섯 가지**:
  1. **원형 펄스 링** (Circular Bass Ring) — 저음이 아래쪽에 고정된 좌우 대칭 72개 방사형 바, 베이스 펄스로 커지는 링, 회전 아크
  2. **미러 바 스펙트럼** (Mirrored Bars) — 중앙 저음 → 양끝 고음으로 퍼지는 52개 미러 바 + 반사광
  3. **시네마틱 웨이브폼** (Smooth Wave) — 3겹 스무스 곡선 웨이브 + 중앙 베이스 오브
  4. **보케·비 파티클** (Rain / Bokeh Atmosphere) — 결정적(seeded) 보케 28개 + 빗줄 84개, 비트에 반응하는 바닥 물빛
  5. **미니멀 앰비언트** (Minimal Ambient) — 얇은 헤어라인·스펙트럼 틱·이동하는 도트, 제목·가사 집중형
- **컬러 테마 다섯 가지**: 미드나잇 골드 · 네온 시안 · 로즈 선셋 · 포레스트 앰버 · 모노크롬 에디토리얼.
- **가사 타이포그래피**: 중앙 강조 / 하단 자막 / **카라오케 하이라이트 진행 바**(줄 단위 글자 진행 클리핑 + 언더라인 바), 이전·다음 줄 미리보기, 글자 크기·그림자·외곽선 슬라이더. 자동 줄바꿈(한글 글자 단위 하드 브레이크 포함).

## 4. 오디오 분석 — OfflineAudioContext 사전 FFT + 실시간 AnalyserNode

```
[음원 파일] ─▶ OfflineAudioContext.decodeAudioData (48kHz)
                 └─ 프레임별 2048-point Hann FFT (30fps) → 32 로그 밴드(40Hz~16kHz)
                     → 베이스/미드/하이/레벨 정규화 + 베이스 플럭스 온셋 비트 펄스
[재생 중]  BufferSource ─▶ Gain ─▶ AnalyserNode(fftSize 2048, smoothing .72) ─▶ 출력 + 실시간 미터
[렌더 중]  BufferSource ─▶ Gain ─▶ MediaStreamAudioDestinationNode ─▶ MediaRecorder 오디오 트랙
```

- **사전 분석**: 30fps 타임라인의 2048-point FFT(직접 구현 radix-2)를 청크 단위로 비동기 처리해 UI를 막지 않고 진행률을 표시합니다. 10초 데모 기준 300프레임·약 19비트가 검출됩니다.
- **실시간 프리뷰**: 재생 중에는 `AnalyserNode.getByteFrequencyData`의 32밴드를 사용해 라이브로 반응하고, 일시정지·시크·렌더링 시에는 사전 분석 프레임을 사용해 결정적(재현 가능)인 프레임을 그립니다.

## 5. 영상 렌더링 · 다운로드 (무워터마크)

- **엔진**: `MediaRecorder` + `canvas.captureStream(30)` + `AudioContext.createMediaStreamDestination()`으로 화면과 오디오를 하나의 `MediaStream`으로 합쳐 녹화합니다.
- **코덱 폴백**: `video/webm;codecs=vp9,opus` → `video/webm;codecs=vp8,opus` → `video/webm` 순으로 `MediaRecorder.isTypeSupported` 런타임 확인.
- **WebCodecs 배지**: `VideoEncoder`/`AudioEncoder` 노출 여부를 배지로 표시하고 "고속 인코딩 향후 확장" 안내를 제공합니다(현재 버전은 모든 브라우저에서 동작하는 MediaRecorder 실시간 녹화 사용).
- **렌더 구간**: 전체 곡 / 시작·종료 초 직접 입력 / 10·15·30·60초 빠른 선택. 한 번에 최대 10분.
- **진행 UI**: 진행률 바·퍼센트·경과/전체 초·남은 시간·**중단** 버튼. 완료 즉시 앱 내 `<video controls playsinline>` 미리보기 플레이어와 **원클릭 다운로드** (`{제목}_{16x9|9x16}.webm`, 예: `Neon_Pulse_16x9.webm`).
- **썸네일 PNG**: 현재 프레임을 16:9 → **1280×720**, 9:16 → **1080×1920** 오프스크린 캔버스에 다시 그려 `{제목}_{16x9|9x16}_thumb.png`로 저장합니다.
- 렌더링은 실시간 녹화(1× 속도) 방식이므로 3초 구간은 약 3초, 1분 곡은 약 1분이 걸립니다. 렌더 중에는 탭을 유지해야 합니다.

## 6. 표준·정책

- **외부 요청 0건**: 외부 스크립트·CDN·웹폰트·외부 이미지·외부 오디오 없음. 폰트는 시스템 폰트 스택, 아이콘은 인라인 SVG/이모지.
- **고정 도구 개수 표기 0건**, 구 `tistory.com` 주소 0건.
- 푸터: `전체 도구 모음(https://yunhaer.com/)` + 정책 링크(소개·이용약관·개인정보처리방침·면책·법적 고지·문의) + `contact@yunhaer.com`(수신 전용) 안내.
- `#tool-disclaimer`: 비전문가 제작 참고용, 브라우저 로컬 처리, 렌더 중 탭 유지·긴 곡 PC 권장, WebM 출력, 저작권·게시 책임 이용자 본인. 공식 출처: MDN Web Audio API · OfflineAudioContext · MediaRecorder · HTMLCanvasElement.captureStream · AnalyserNode · MediaStreamAudioDestinationNode · W3C Web Audio API 명세 · W3C Media Capture from DOM Elements.
- 테마 설정만 `localStorage['yunhaer-bf-theme']`에 저장, 그 외 저장·전송 없음.

## 7. 검증

`qa-work/audio-reactive-mv-studio/verify_local.py` — 로컬 HTTP 서버에서 Playwright로 전수 검증합니다.

- 6파일 HTTP 200 · 정적 규칙(고정 숫자 0·구 주소 0·제3자 요청 0·FAQ↔JSON-LD 일치) · 공식 출처 전수 HTTP 200.
- 390×844 / 360px 다크·라이트·1280×800 가로 넘침 0, 콘솔 에러 0, pageerror 0.
- 내장 데모 트랙 로드 → FFT 분석 완료(300프레임·비트 검출) → 재생/일시정지 → 16:9↔9:16 전환·해상도 → 비주얼라이저 다섯 가지(캔버스 시그니처 상이) → 컬러 테마 다섯 가지 → LRC/SRT/일반 텍스트 가사 파싱·균등 배분·카라오케 → `BEAT FRAME` 무가사 모드 전환 → 커버 업로드·슬라이더.
- **실제 3초 구간 영상 렌더링** → 출력 `.webm` 바이트 > 0 · EBML 시그니처(`1a 45 df a3`) · ffprobe VP9 1280×720 + Opus 48kHz 스테레오 오디오 트랙 · <video> 메타데이터 로드·재생 · 다운로드 파일명 확인.
- **썸네일 PNG** 다운로드 시그니처(`89 50 4E 47`) · 16:9 1280×720 / 9:16 1080×1920 해상도(Pillow).
- 스크린샷: `qa-work/audio-reactive-mv-studio/verify_out/local_1280_16x9.png`, `local_390_9x16.png`, `local_390_light.png` 외.

## 8. 면책

이 도구는 브라우저 로컬 처리 기반의 비전문가 제작 참고용 MV·쇼츠 제작 도구로, 전문 영상 편집·인코딩 소프트웨어를 대체하지 않습니다. 렌더링은 실시간 녹화 방식이라 렌더 중 탭을 닫으면 결과가 저장되지 않을 수 있으니 탭을 유지하고 긴 곡은 PC에서 작업하세요. 출력물은 WebM 형식이며 일부 편집 앱·기기에서는 호환이 다를 수 있습니다. 입력한 음원·커버·가사의 저작권과 결과물의 게시·상업적 이용 가능 여부를 최종 확인하고 사용할 책임은 이용자 본인에게 있습니다.
