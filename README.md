# 생활한입 생활 계산기 모음

네이버 블로그 **생활한입**의 무료 생활 계산기 모음입니다. 설치 없이 브라우저에서 바로 쓰는 모바일 퍼스트 단일 HTML 계산기들을 GitHub Pages로 배포합니다.

- 블로그: <https://m.blog.naver.com/life_hanip>
- 라이브(홈): <https://haropapa.github.io/life-hanip-tools/>
- 라이브(1호 계산기): <https://haropapa.github.io/life-hanip-tools/salary-2027.html>
- 라이브(2호 계산기): <https://haropapa.github.io/life-hanip-tools/lotto.html>
- 라이브(3호 계산기): <https://haropapa.github.io/life-hanip-tools/energy.html>
- 라이브(4호 계산기): <https://haropapa.github.io/life-hanip-tools/car-tax.html>
- 라이브(5호 계산기): <https://haropapa.github.io/life-hanip-tools/yearend-2027.html>
- 라이브(6호 계산기): <https://haropapa.github.io/life-hanip-tools/parental-leave-2027.html>
- 라이브(7호 계산기): <https://haropapa.github.io/life-hanip-tools/severance-2027.html>

## 계산기 목록

| 번호 | 계산기 | 상태 | 경로 |
| --- | --- | --- | --- |
| 1호 | 2027 연봉 실수령액 계산기 | 오픈 | [`salary-2027.html`](./salary-2027.html) |
| 2호 | 로또 6/45 번호 생성기 | 오픈 | [`lotto.html`](./lotto.html) |
| 3호 | 난방비·전기요금 계산기 (한전 주택용·서울 도시가스) | 오픈 | [`energy.html`](./energy.html) |
| 4호 | 2027 자동차세 연납 계산기 | 오픈 | [`car-tax.html`](./car-tax.html) |
| 5호 | 2027 연말정산 간이 환급·공제 계산기 (2026년 귀속) | 오픈 | [`yearend-2027.html`](./yearend-2027.html) |
| 6호 | 2027 육아휴직 급여 계산기 (일반·6+6·한부모) | 오픈 | [`parental-leave-2027.html`](./parental-leave-2027.html) |
| 7호 | 2027 퇴직금 계산기 (상여금·연차수당·통상임금 비교) | 오픈 | [`severance-2027.html`](./severance-2027.html) |
| 준비 중 | 부모급여·아동수당 | 준비 중 | - |
| 준비 중 | 주휴수당 | 준비 중 | - |
| 준비 중 | 아기 개월수·디데이 | 준비 중 | - |
| 준비 중 | 예·적금·대출 이자 | 준비 중 | - |

## 구성

- `index.html` — 생활한입 생활 계산기 모음 허브 (외부 CDN 의존성 없음)
- `salary-2027.html` — 2027 연봉 실수령액 계산기 (단일 HTML)
- `lotto.html` — 로또 6/45 번호 생성기 (단일 HTML)
- `energy.html` — 난방비·전기요금 계산기 (단일 HTML · 2026-12-24 요금표 기준)
- `car-tax.html` — 2027 자동차세 연납 계산기 (단일 HTML · 현행 시행령 공제율 5% 기준, 설정값은 상단 `CONFIG`)
- `yearend-2027.html` — 2027 연말정산 간이 환급·공제 계산기 (단일 HTML · 2026년 귀속 세법 기준)
- `parental-leave-2027.html` — 2027 육아휴직 급여 계산기 (단일 HTML · 2026-12-30 확인 현행 기준, 일반·6+6·한부모)
- `severance-2027.html` — 2027 퇴직금 계산기 (단일 HTML · 2026-12-30 확인 현행 기준, 세전)

## 배포

- GitHub Pages, `main` 브랜치 `/` 루트에서 서빙합니다.
- 모든 파일은 정적 HTML이며 서버·빌드 과정이 필요 없습니다.
- 새 계산기를 추가하면 해당 HTML을 저장소 루트에 두고 `index.html`의 카드를 준비 중 → 오픈으로 바꿉니다.

## 참고

- 계산 결과는 참고용이며, 실제 금액·세율·지원 기준은 개인 상황과 정부 정책에 따라 달라질 수 있습니다.
- © 2026 생활한입
