# 집관리 - 관리비·임대차·하자 (빌드 실행 저장소)

이 공개 저장소는 빌드 실행 전용입니다. 앱 소스, 서명키, 광고 ID는 비공개
저장소 `G9`에만 있으며, 빌드할 때 토큰으로 체크아웃합니다.
APK/AAB는 이 저장소에 남기지 않고 비공개 저장소 Releases로 되돌립니다.

- `.github/workflows/build.yml` — 수동 실행 빌드
- `.github/scripts/guard.sh` — 소스·키·산출물이 공개 저장소에 있으면 빌드 실패
- `privacy.html` — 개인정보처리방침
- `app-ads.txt` — 광고 판매자 선언
- `app-config.json` — 강제 업데이트 기준 버전
