# OPIc IM2+ Master Studio (Modular JSON + Korean Toggle Edition)

GitHub 및 Google Cloud 추가 설정 없이 동작하는 **모듈형 JSON 기반 OPIc IM2+ 학습 웹 앱**입니다.

## 폴더 구조
```text
opic-im2-studio/
├── index.html          # 메인 웹 앱 (전체 해석 토글, 3블록 키워드 훈련, 녹음/STT, 자동 교정)
├── README.md           # 안내 문서
└── scripts/
    ├── manifest.json   # 챕터 및 주제 목록 매핑
    ├── ch01_background/# Ch 1. 기본 & 백그라운드 (t01~t03)
    ├── ch02_lifestyle/ # Ch 2. 여가 & 라이프스타일 (t04~t06)
    ├── ch03_travel/    # Ch 3. 여행 & 야외 활동 (t07~t09)
    └── ch04_roleplay/  # Ch 4. 실전 롤플레이 (t10~t12)
```

## 주요 기능
1. **전체 해석 토글 모드**: 기본 화면은 영어 질문과 3블록 키워드·영문에 집중하고, 상단 `[한글 해석 보기]` 토글 버튼으로 질문·3블록 답변·만능 표현의 한글 해석을 한 번에 켜고 끌 수 있습니다.
2. **본문 가리기 (키워드 훈련 모드)**: 영어 본문을 블러 처리하고 핵심 키워드 배지만 보면서 실전처럼 말하는 연습을 지원합니다.
3. **JSON 모듈 구조**: `scripts/chXX/*.json` 파일의 `text` 및 `ko` 항목만 수정해 덮어쓰면 `index.html` 수정 없이 즉시 반영됩니다.
