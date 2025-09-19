# 기여 가이드라인

Neural Guardian 프로젝트에 기여해주셔서 감사합니다! 이 문서는 프로젝트에 기여하는 방법을 안내합니다.

## 기여 방법

### 1. 이슈 보고

버그를 발견하거나 새로운 기능을 제안하고 싶다면:

1. [Issues](https://github.com/tjwlstj/neural-guardian/issues)에서 기존 이슈를 확인해주세요
2. 중복되지 않는다면 새로운 이슈를 생성해주세요
3. 명확하고 상세한 설명을 포함해주세요

### 2. 코드 기여

1. 저장소를 포크합니다
2. 새로운 브랜치를 생성합니다: `git checkout -b feature/your-feature-name`
3. 변경사항을 커밋합니다: `git commit -m 'Add some feature'`
4. 브랜치에 푸시합니다: `git push origin feature/your-feature-name`
5. Pull Request를 생성합니다

### 3. 문서 기여

- 문서 개선, 번역, 예제 추가 등 모든 문서 관련 기여를 환영합니다
- `docs/` 디렉토리에서 관련 파일을 찾아 수정해주세요

## 코딩 스타일

- **Kotlin**: [Kotlin Coding Conventions](https://kotlinlang.org/docs/coding-conventions.html) 준수
- **Swift**: [Swift API Design Guidelines](https://swift.org/documentation/api-design-guidelines/) 준수
- **Python**: [PEP 8](https://www.python.org/dev/peps/pep-0008/) 준수
- **JavaScript**: [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript) 준수

## 커밋 메시지 규칙

```
type(scope): subject

body

footer
```

### Type
- `feat`: 새로운 기능
- `fix`: 버그 수정
- `docs`: 문서 변경
- `style`: 코드 스타일 변경 (포매팅, 세미콜론 등)
- `refactor`: 코드 리팩토링
- `test`: 테스트 추가 또는 수정
- `chore`: 빌드 프로세스 또는 보조 도구 변경

### 예시
```
feat(auth): add biometric authentication support

Implement fingerprint and face recognition for enhanced security.
Support for both Android and iOS platforms.

Closes #123
```

## 개발 환경 설정

### 필요 도구
- Node.js 18+
- Python 3.8+
- Android Studio (Android 개발)
- Xcode (iOS 개발)
- Docker

### 설치 및 실행
```bash
# 저장소 클론
git clone https://github.com/tjwlstj/neural-guardian.git
cd neural-guardian

# 의존성 설치
npm install
pip install -r requirements.txt

# 개발 서버 실행
npm run dev
```

## 테스트

모든 Pull Request는 테스트를 포함해야 합니다:

```bash
# 테스트 실행
npm test
python -m pytest

# 코드 커버리지 확인
npm run coverage
```

## 보안 이슈

보안 관련 이슈는 공개 이슈 트래커에 보고하지 마세요. 대신 이메일로 직접 연락해주세요.

## 라이선스

기여하신 코드는 MIT 라이선스 하에 배포됩니다.

## 질문이 있으신가요?

언제든지 이슈를 생성하거나 토론에 참여해주세요. 커뮤니티의 도움을 받을 수 있습니다!
