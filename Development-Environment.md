# 🛠 Development Environment Setup

## 📌 Required Tools
| Tool | Version | Description |
|------|---------|-------------|
| IntelliJ IDEA | 2023.3+ | Ultimate 추천 |
| JDK | 17 | Spring Boot 3.x 호환 |
| Kotlin | 1.9.x | Latest stable |
| Gradle | 8.x | Kotlin DSL 사용 |

## ⚙️ Environment Setup

### 1. IntelliJ IDEA 설정
```kotlin
// 1. Kotlin Plugin 설치 확인
Settings → Plugins → Kotlin

// 2. Kotlin 컴파일러 설정
Settings → Build → Compiler → Kotlin Compiler
- Target JVM Version: 17
- Language Version: 1.9
- API Version: 1.9