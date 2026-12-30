# ShiroLab 발행 및 운영

1. Notion에서 상세 기록을 관리합니다. 공개할 주제만 골라 템플릿으로 Markdown 초안을 작성합니다.
2. 내부 로그, 고객 정보, 비공개 탐지 로직이 없는지 확인하고 공개 승인을 받습니다. 승인 전에는 Public 저장소에 업로드하지 않습니다.
3. 승인된 글을 `_posts/YYYY-MM-DD-post-slug.md`에 등록합니다. categories는 Learning, Research, Projects 중 하나를 사용하고 영문 소문자·하이픈 태그를 3~6개 붙입니다.
4. Learning 글에는 series를 splunk, cloud-security, other-learning 중 하나로, series_order를 실제 학습 순서로 입력합니다.
5. 이미지 경로는 `assets/images/YYYY/post-slug/`로 유지합니다. 짧은 예제는 언어가 지정된 코드 블록을 쓰고, 긴 코드는 별도 프로젝트 저장소를 연결합니다. Sigma는 yaml, Python은 python을 사용합니다. 지원되지 않는 쿼리 언어는 text로 표시합니다. Mermaid 글에는 mermaid: true를 지정합니다.
6. main 커밋 후 Actions의 Build and Deploy 성공 여부를 확인하고 실제 링크를 PC·모바일로 확인합니다. 기존 글도 파일을 수정하고 같은 순서로 검증합니다.
7. 스타터의 빌드 워크플로와 테마 기본 구조를 유지하고, 업그레이드 시 Chirpy 릴리스 노트와 빌드 결과를 먼저 확인합니다.
