스톤에이지 실험용 Android 프로젝트 0.1

현재 포함:
- 가로 화면 전투 테스트
- 카르노스/트리케라 임시 이모지 캐릭터
- 대기/공격 모션(간단한 2D 애니메이션)
- 일반 공격, 필살기, 체력바, 승패, 다시하기
- GitHub Actions 자동 APK 빌드 설정

중요: 이번 버전은 3D GLB 모델을 실제로 렌더링하지 않습니다. 실제 3D 모델, 리깅, 관절 애니메이션은 후속 작업입니다.

휴대폰에서 업로드:
1. GitHub에서 New repository 생성 (예: stone-age-battle), Public/Private 아무거나 선택.
2. 저장소 화면에서 Add file > Upload files 선택.
3. 이 ZIP의 압축을 푼 폴더 안 파일/폴더 전체를 업로드합니다. .github 폴더도 포함해야 합니다.
4. Commit changes.
5. Actions 탭 > Build Android APK > Run workflow.
6. 빌드가 끝나면 해당 실행 기록의 Artifacts에서 StoneAge-Battle-debug-apk 다운로드.
7. ZIP을 풀고 app-debug.apk를 설치합니다. Android가 출처를 물으면 브라우저/파일 앱의 '이 앱에서 알 수 없는 앱 설치'를 허용해야 할 수 있습니다.

GitHub 계정 비밀번호나 인증코드를 누구에게도 공유하지 마세요.
