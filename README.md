[README.md](https://github.com/user-attachments/files/36419114/README.md)
# 🌦️ 시간별 날씨 시각화 (Streamlit + Plotly + Gemini)

Gemini API로 특정 날짜·지역의 시간별 기상 데이터(기온, 습도, 강수량)를 수집하고,
Plotly 그래프로 시각화하는 Streamlit 웹 앱입니다.

## 주요 기능

- Gemini API를 통한 시간별 기온·습도·강수량 데이터 수집
- mermaid `xychart-beta` 형식 응답 자동 파싱
- Plotly 이중 축 그래프 (기온/습도) + 강수량 막대 그래프
- 최고·최저 기온, 평균 습도, 총 강수량 요약 지표
- 데이터 표 확인 및 CSV 다운로드
- 날짜·지역·모델을 사이드바에서 변경 가능
- 응답 1시간 캐싱으로 API 호출 절약

## 프로젝트 구조

```
.
├── app.py              # Streamlit 앱 본체
├── requirements.txt    # 의존성 목록
└── README.md
```

## 설치 및 실행

Python 3.10 이상을 권장합니다.

```bash
# 1. 의존성 설치
pip install -r requirements.txt

# 2. 앱 실행
streamlit run app.py
```

브라우저에서 `http://localhost:8501`이 열립니다.

## API 키 설정

[Google AI Studio](https://aistudio.google.com/)에서 Gemini API 키를 발급받은 뒤, 아래 방법 중 하나로 설정합니다.
우선순위는 위에서부터 아래 순서입니다.

**1) Streamlit secrets (권장)**

`.streamlit/secrets.toml` 파일을 만들고 다음을 추가합니다.

```toml
GEMINI_API_KEY = "여기에_API_키"
```

**2) 환경변수**

```bash
# macOS / Linux
export GEMINI_API_KEY="여기에_API_키"

# Windows (PowerShell)
$env:GEMINI_API_KEY="여기에_API_키"
```

**3) 사이드바 직접 입력**

위 두 가지가 없으면 앱 사이드바에 키 입력창이 나타납니다.

> ⚠️ `.streamlit/secrets.toml`은 절대 GitHub에 올리지 마세요. `.gitignore`에 추가해야 합니다.
>
> ```
> .streamlit/secrets.toml
> ```

## 사용 방법

1. 사이드바에서 **모델**, **지역**, **날짜**를 설정합니다.
2. **데이터 수집 및 시각화** 버튼을 클릭합니다.
3. 그래프, 요약 지표, 상세 요약, 데이터 표를 확인합니다.

## Gemini 응답 형식

앱은 프롬프트로 아래 형식의 응답을 요청하고 정규식으로 파싱합니다.

```
xychart-beta
title "2022-08-20 서울 강남 시간별 기온(℃) 및 습도(%)"
x-axis [0, 2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22]
y-axis "수치" 0 --> 100
line [24.5, 24.2, ...]   # 기온
line [92, 93, ...]       # 습도

시간별 강수량(mm): [0, 0, ...]
```

시간별 강수량 줄이 없으면 요약 문장(예: "14시~16시 사이 약 5.5mm")에서
시간 범위와 강수량을 추정해 해당 구간에 균등 분배합니다.

## Streamlit Community Cloud 배포

1. 프로젝트를 GitHub 저장소에 push 합니다. (`app.py`, `requirements.txt` 포함)
2. [share.streamlit.io](https://share.streamlit.io)에서 저장소를 연결하고 `app.py`를 메인 파일로 지정합니다.
3. **Advanced settings → Secrets**에 다음을 입력합니다.

   ```toml
   GEMINI_API_KEY = "여기에_API_키"
   ```

4. **Deploy**를 클릭합니다.

## 주의사항

- Gemini는 기상 데이터베이스가 아니므로, 응답 값이 실제 관측값과 다르거나 생성된 값일 수 있습니다.
  응답에 "기상청 ASOS 기반"이라고 표시되어도 실제 관측 데이터라는 보장은 없습니다.
- 정확한 데이터가 필요하다면 다음 방법을 고려하세요.
  - Gemini의 Google Search 그라운딩 기능 사용
  - [공공데이터포털](https://www.data.go.kr)의 기상청 ASOS 시간자료 API로 데이터를 수집하고, Gemini는 요약에만 활용
- 응답 형식이 어긋나면 파싱에 실패할 수 있으며, 이 경우 에러 메시지와 함께 원본 응답을 보여줍니다.
  안정성을 높이려면 JSON 응답(`response_mime_type="application/json"`) 방식으로 변경할 수 있습니다.

## 기술 스택

- [Streamlit](https://streamlit.io/)
- [Plotly](https://plotly.com/python/)
- [pandas](https://pandas.pydata.org/)
- [Google Gen AI SDK (`google-genai`)](https://ai.google.dev/gemini-api/docs)
