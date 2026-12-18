# 헤드트래킹 스플랫 — 프롬프트 가이드

## 1. 프롬프트

```
레퍼런스: https://www.instagram.com/share/HPBuAQ1U7

[목표]
이미지 한 장을 가우시안 스플랫으로 변환하고, 웹캠 헤드트래킹(MediaPipe)으로
화면이 창문처럼 움직이는 전체화면 웹페이지를 만들어줘.

[이미지 → 스플랫]
- 원본 이미지는 첨부한 깨끗한 이미지(윤곽선·표시 없음)를 사용해.
- Apple SHARP로 단일 이미지를 스플랫으로 변환해. GPU가 필요하면 Colab T4를 써도 좋아.
- 결과 .ply는 splat-transform으로 .sog로 압축해줘.

[렌더링/트래킹]
- Three.js + Spark 렌더러로 .sog를 렌더링해.
- 페이지에 들어오자마자 카메라 권한을 요청하고 헤드트래킹을 시작해.
  카메라 영상·얼굴 미리보기는 화면에 절대 표시하지 마.
- 고정점(피벗)은 전경이 아니라 장면 안쪽 깊은 지점(끝벽 문 근처)에 둬.
  머리를 움직여도 그 지점은 화면에서 제자리에 있고, 전경이 앞을 쓸고 지나가야 해.
- 각도는 과감하게: 한쪽으로 움직이면 반대쪽 벽이 화면 밖으로 사라질 정도.
- 움직임 크기 0.5 고정, 확대는 얼굴이 가까워질수록 커지되 최소 95%.

[확장 영역 처리 — 중요]
- SHARP가 원본 이미지 밖으로 확장 생성한 공간은 사용자에게 절대 보여주지 마.
- 이동 범위를 제한해서, 어느 방향으로 움직여도 보이는 영역이
  원본 이미지가 실제로 담고 있던 영역(원본 화각의 약 90% 안쪽)을 벗어나지 않게 해.
- 기본 화면은 원본 중앙 일부만 보여줘도 돼. 움직임 여유를 확보하는 게 우선이야.

[화면/UI]
- 장면이 웹페이지 전체를 꽉 채우게 해. 설명글, 버튼, 슬라이더, 확대 표시 등 UI는 전부 제거.
- 좌측 하단에 큰 흰색 글자 "BORING", 그 오른쪽에 아래 문단, 그 아래 밑줄 친 링크.
'''
Literally the most boring website you gonna see. Nothing to buy,
nothing to book, nothing happens. Move your head and the screen
pretends to be a window, which is still the most exciting thing here.
Please lower your expectations accordingly.

<u>Book Your Charter →</u>
'''

[검증]
- 주기 전에 원본 이미지와 나란히 비교해서 검토해.
  특히 전경 천장·바닥이 뭉개지거나 점박이·자글거림이 생기면 안 돼.
- 스플랫 데이터(불투명도·스케일·색감)를 임의로 보정하지 마. 원본 그대로 써.
```


## 2. 다른 이미지로 재사용하기 (내 컴퓨터에서 화면까지)

### 전체 파이프라인
```
이미지 준비 → Colab SHARP → .sog 변환 → 뷰어 HTML에 교체
```

### 단계별

**① 이미지 준비**
- 깨끗한 원본 이미지 1장. 윤곽선·글자·표시가 있으면 장면에 그대로 구워진다.
- 깊이감이 있는 장면(복도, 방, 골목)이 효과적이다. 전경/배경 구분이 뚜렷할수록 좋다.

**② Colab에서 SHARP 실행**
- 노트북(or PC): https://colab.research.google.com (T4 GPU 런타임)
- 셀 1: ml-sharp 클론·설치 (약 5분)
- 셀 2: 이미지 업로드
- 셀 3: `sharp predict -i 이미지 -o 출력폴더` 실행 → .ply 생성 (약 63MB)
- 셀 4: 다운로드
- 로컬 GPU가 있으면: `git clone https://github.com/apple-aiml-research/ml-sharp` 후 같은 명령 실행.

**③ .sog로 압축**
```bash
npx @playcanvas/splat-transform input.ply output.sog
```
- 63MB → 약 11MB. 웹 로딩에 적합하다.

**④ 뷰어 화면 만들기 (내 컴퓨터에서)**
- head-tracking-kit.zip의 `index.html`이 최종 뷰어 소스다. 상단 CONFIG만 바꾸면 된다. 구조:
  - Three.js + Spark 번들 로드
  - `corridor.sog`를 SplatMesh로 로드
  - MediaPipe Face Mesh로 얼굴 위치 추적 → 오프액시스 프러스텀 카메라
  - 고정점은 장면 깊은 지점, 이동 범위는 원본 화각 90% 안쪽으로 제한
  - 움직임 0.5, 확대 최소 95%, 얼굴 미리보기 없음, 전체화면 + BORING 문구
- 새 이미지로 바꾸려면:
  1. 새 .sog 파일을 뷰어 폴더에 넣고 파일명 참조만 교체
  2. 고정점 깊이를 새 장면에 맞게 조정 (장면 안쪽 깊은 지점의 거리)
  3. 로컬 실행: 폴더에서 `python -m http.server 8000` → http://localhost:8000
     (카메라는 localhost 또는 HTTPS에서만 동작)

### 주의사항
- SHARP 모델 가중치는 비상업 연구 전용 라이선스. 개인 실험용으로만.
- 원본 이미지의 권리도 별도 확인. 샘플 복도 이미지 출처:
  https://www.fab.com/listings/d825ff9c-77da-45a4-9619-c989e6dfdda6
- 스플랫 데이터를 보정(불투명도·스케일·색감)하면 점박이가 생길 수 있다. 원본 그대로 사용.
- 확장 생성 영역은 이동 범위 제한으로 숨기는 것이 핵심. 기본 화면이 좁아지는 건 감수한다.
