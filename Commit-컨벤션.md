커밋 컨벤션은 소문자로 작성하도록 합니다

커밋 유형 | 의미
  -- | --
  feat | 새로운 기능 추가, 컴포넌트 파일 생성
  fix | 코드(버그) 또는 UI의 문제 해결
  docs | 문서 수정
  style | 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우 (엔터 쳐서 한줄 비우는 경우)
  refactor | 코드 리팩토링
  test | 테스트 코드, 리팩토링 테스트 코드 추가, 더미 데이터 사용시
  chore | 패키지 매니저 수정, 그 외 기타 수정 ex) .gitignore
  design | CSS 등 사용자 UI 디자인 변경 (tailwind 사용시)
  types | 타입 및 인터페이스 정의
  comment | 필요한 주석 추가 및 변경
  rename | 파일 또는 폴더 명을 수정하거나 옮기는 작업만인 경우
  delete | 파일을 삭제하는 작업만 수행한 경우
  revert | 원래의 코드로 되돌리는 경우
  init | 초기화 관련 작업
  !BREAKING CHANGE | 커다란 API 변경의 경우
  !HOTFIX | 급하게 치명적인 버그를 고쳐야 하는 경우