# 헤드트래킹 스플랫 키트

3D 가우시안 스플래팅으로 2D → 3D 변환하여 Three.js, Spark 라이브러리로 움직임 효과를 추가했습니다.  
마우스 또는 카메라로 이미지를 움직일 수 있습니다.  

`Head-Tracking-exemple.html`로 결과를 바로 확인 가능합니다.
- 크롬 설정 → 시스템 → "가능한 경우 그래픽 가속 사용" **ON**

## 미리보기
https://github.com/user-attachments/assets/f9967188-6335-4fd0-8bb8-ef3b74243f6c

## 먼저 실행해 보기 (내 컴퓨터)

Windows: `start.bat` 더블클릭 (Python 필요)  
Mac: `start.command` 더블클릭 (Python 필요)  
또는 이 폴더에서:  

```
python -m http.server 8000
```

브라우저에서 http://localhost:8000 접속 → 카메라 권한 허용.
카메라는 localhost 또는 HTTPS에서만 동작하고, 얼굴 영상은 화면에 표시되지 않습니다.
파일을 더블클릭(file://)하면 스플랫 로딩과 카메라가 막힐 수 있습니다.

## 다른 이미지로 바꾸기

### 1. 이미지 준비
- 깨끗한 원본 1장. 윤곽선·글자·표시가 있으면 장면에 그대로 구워집니다.
- 깊이감이 있는 장면(복도, 방, 골목)이 효과적입니다.

### 2. Colab에서 SHARP 실행 (GPU)
- 이 키트에 포함된 `Apple_SHARP.ipynb`를 Colab에 업로드해 여세요.
  (런타임 유형: T4 GPU)
- 셀을 순서대로 실행하세요. 셀 2에서 이미지를 업로드하면 파일명이 자동으로 `input`으로 통일되고, 셀 5에서 `input.sog`가 다운로드됩니다.  
  .ply 생성과 .sog 압축까지 노트북 안에서 끝납니다.
- 로컬 GPU가 있으면: `git clone https://github.com/apple-aiml-research/ml-sharp`  
  이후 `sharp predict -i 이미지 -o 출력폴더`,  
  이어서 `npx @playcanvas/splat-transform input.ply scene.sog`

### 3. .sog 준비
다운로드한 `input.sog`를 `scene.sog`로 이름 바꿔 사용하세요.
경량본(scene-lite.sog)은 선택 사항입니다. 만들지 않았다면
`index.html`의 CONFIG에서 SPLAT_LITE_URL을 SPLAT_URL과 같은 값으로
두세요. (안 그러면 GPU 없는 환경에서 로딩 실패)

### 4. 뷰어에 교체
1. 새 `scene.sog`를 `assets/`에 넣고 기존 파일과 교체합니다.
2. `index.html` 상단 CONFIG에서 `PIVOT_D`를 새 장면 안쪽 깊은 지점의
   거리(m)로 조정합니다. 복도는 끝벽 문 약 20m, 작은 방은 5~10부터 시도.
   - 너무 작으면 배경이 통으로 흔들리고, 너무 크면 전경이 덜 쓸립니다.
3. 문구는 HTML의 `.bigword`(큰 글자)와 `.stage-caption`(문단)에서 교체합니다.
4. 다시 `python -m http.server 8000` 으로 확인합니다.

## CONFIG 값 설명 (최종본 고정값)
- `MOVEMENT: 0.5` — 움직임 크기
- `SAFE: 0.90` — 원본 화각 90% 안쪽만 노출. SHARP가 원본 밖으로
  확장 생성한 공간(자글거림의 원인)을 절대 보여주지 않는 핵심 장치
- `VIEW_CROP: 0.64` — 기본 화면은 원본 중앙 64%. 움직임 여유를 사는 값
- `TAN_H/TAN_V` — SHARP가 추정한 원본 화각. 복도 이미지 기준값이라
  가로세로 비율이 크게 다른 이미지면 비율에 맞춰 조정하세요.
- 확대 최소 95%는 코드에 고정되어 있고 화면에 표시되지 않습니다.

## 주의
- SHARP 모델 가중치는 비상업 연구 전용 라이선스입니다. 개인 실험용으로만.
- 원본 이미지의 권리도 별도로 확인하세요.
- 샘플 복도 이미지 출처: [Derelict Corridor Megascans Sample](https://www.fab.com/listings/d825ff9c-77da-45a4-9619-c989e6dfdda6)
- 처음부터 한 번에 최종본까지 가는 프롬프트는 `prompt-guide.md` 참고.


## 블로그
- [헤드 트래킹 페이지 만들기(feat.Muse)](https://cloakinghost.tistory.com/210)
