# 공기청정기 캡스톤 디자인 (Air Purifier Capstone Design)

> 미세먼지 센서로 공기 질을 감지해 자동으로 작동하는 공기청정기
> An air purifier that reads a dust sensor and runs automatically

## 소개 / Overview

대학 캡스톤 디자인 팀 프로젝트(3인)의 기획·세부계획 자료입니다. 미세먼지 센서로 공기 중 먼지를 감지하고, 농도에 따라 팬을 자동 제어하는 공기청정기를 목표로 했습니다.
Planning materials from a three-person university capstone project: a purifier that detects airborne dust with a sensor and controls the fan automatically.

## 목표 단계 / Goals

1. **최소 / Minimum** — 버튼으로 작동하는 공기청정기 / button-operated purifier
2. **확장 / Extended** — 먼지를 감지해 스스로 작동 / sensor-driven auto mode
3. **최대 / Stretch** — 인터페이스로 제어 / controlled through a UI

## 구성 부품 / Planned Parts

- 몸체: 플라스틱 통 또는 아크릴판 (시인성·가공성) / body: plastic container or acrylic panels
- 필터: H11 HEPA 계열 (통기성과 부품 과부하 고려) / H11 HEPA-class filter
- 팬: 원심팬 (저소음·고압) / centrifugal fan
- 센서: 광학식 먼지 센서 모듈 (5–7 V, 검출 입자 > 0.8 µm) / optical dust sensor
- 제어: Raspberry Pi 4 또는 Arduino Uno / Raspberry Pi 4 or Arduino Uno

## 문서 / Documents

- [캡스톤 기획서](docs/capstone-proposal.pptx) · [수정본](docs/capstone-proposal-v2.pptx)
- [세부 계획서 (부품 선정)](docs/capstone-detailed-plan.pptx)
- [참고 자료](docs/capstone-reference.pdf)
