# OPIc IM2+ Master Studio (Modular JSON Edition)

GitHub 및 Google Cloud 추가 설정 없이 동작하는 **모듈형 JSON 기반 OPIc IM2+ 학습 웹 앱**입니다.

## 폴더 구조
```text
opic-im2-studio/
├── index.html                      # 메인 웹 앱 (UI, 녹음/STT, 자동 교정, AudioController 뼈대)
├── README.md                       # 안내 문서
└── scripts/
    ├── manifest.json               # 챕터 및 주제 목록 매핑
    ├── ch01_background/            # Ch 1. 기본 & 백그라운드 (t01~t03)
    ├── ch02_lifestyle/             # Ch 2. 여가 & 라이프스타일 (t04~t06)
    ├── ch03_travel/                # Ch 3. 여행 & 야외 활동 (t07~t09)
    └── ch04_roleplay/              # Ch 4. 실전 롤플레이 (t10~t12)
```

## 지문 수정 및 덮어쓰기 방법
1. Google Drive의 `OPIc-lv2/02_Scripts_Database`에 백업된 해당 주제 JSON 파일(예: `t02_work.json`) 또는 GitHub 저장소의 `scripts/ch01_background/t02_work.json`을 엽니다.
2. `blocks` 안의 `keywords` 또는 `text` 내용만 수정한 뒤 같은 파일명으로 덮어쓰기(Commit & Push)하면 `index.html` 수정 없이 즉시 앱에 반영됩니다.
