# Contributing

Thank you for your interest in contributing to Pezzottify! This guide covers how to contribute effectively.

## Getting Started

### Prerequisites

- Git
- Rust toolchain (rustup)
- Node.js (for web frontend)
- Android SDK (for Android app)
- Docker (for integration tests)

### Setting Up Development Environment

1. **Fork the repository**

2. **Clone your fork**

```bash
git clone https://github.com/YOUR-USERNAME/pezzottify
cd pezzottify
```

3. **Set up upstream remote**

```bash
git remote add upstream https://github.com/lelloman/pezzottify.git
```

4. **Install dependencies**

```bash
# Catalog server
cd catalog-server
cargo build

# Web frontend
cd ../web
npm install

# Android
cd ../android
./gradlew build
```

## Development Workflow

### 1. Create a Branch

```bash
git checkout -b feature/your-feature-name
```

### 2. Make Changes

Follow the coding standards for each component:

**Rust (catalog-server):**
- Follow Rust idioms and conventions
- Use `cargo fmt` for formatting
- Run `cargo clippy` for linting
- Add unit tests for new functionality

**Vue 3 (web):**
- Follow Vue 3 Composition API patterns
- Use `npm run format` for formatting
- Follow ESLint rules
- Add component tests

**Kotlin (Android):**
- Follow Kotlin conventions
- Use `ktlint` for formatting
- Follow Android best practices
- Add unit tests

### 3. Test Your Changes

```bash
# Rust
cd catalog-server
cargo test
cargo clippy

# Web
cd web
npm test
npm run lint

# Android
cd android
./gradlew test
./gradlew lint
```

### 4. Commit Changes

Write clear commit messages:

```
feat(catalog): add search result ranking

- Implement popularity-based search ranking
- Add configuration for ranking weights
- Update search tests for new behavior

Closes #123
```

**Commit message format:**

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation only
- `style`: Code style (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance

### 5. Push and Create PR

```bash
git push origin feature/your-feature-name
```

Create a Pull Request via GitHub.

## Coding Standards

### Rust

```rust
// Use meaningful names
fn calculate_popularity_score(items: &[&Track]) -> f64 {
    // ...
}

// Prefer Result for fallible operations
fn get_artist(id: &str) -> Result<Artist, Error> {
    // ...
}

// Document public APIs
/// Retrieves an artist by ID from the catalog.
///
/// Returns None if the artist doesn't exist.
pub fn get_artist(id: &str) -> Option<Artist> {
    // ...
}
```

### Vue 3

```typescript
// Use Composition API
<script setup lang="ts">
const count = ref(0)
const doubleCount = computed(() => count.value * 2)

function increment() {
  count.value++
}
</script>

// Use TypeScript for type safety
interface Props {
  track: Track
  isPlaying: boolean
}

defineProps<Props>()
```

### Kotlin

```kotlin
// Use Kotlin idioms
class UserRepository(
    private val userDao: UserDao
) {
    suspend fun getUser(id: Long): User? {
        return userDao.findById(id)
    }
}

// Document public APIs
/**
 * Retrieves a user by their ID.
 *
 * @param id The user's unique identifier
 * @return The user if found, null otherwise
 */
fun getUser(id: Long): User? {
    return userDao.findById(id)
}
```

## Testing Requirements

- All new functionality must have tests
- Bug fixes must include regression tests
- Maintain or improve test coverage
- Integration tests for API changes

## Pull Request Guidelines

1. **One focus**: PRs should address one feature or fix
2. **Small changes**: Keep PRs under 400 lines when possible
3. **Clear description**: Explain what and why
4. **Link issues**: Reference related issues
5. **Update documentation**: Keep docs in sync
6. **Pass CI**: All checks must pass

### PR Description Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
Describe how changes were tested

## Screenshots (if applicable)
Add screenshots for UI changes

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] CI passes
```

## Issue Tracking

### Reporting Bugs

- Search existing issues first
- Include steps to reproduce
- Describe expected vs actual behavior
- Include environment details (OS, versions)
- Add minimal reproduction code

### Feature Requests

- Describe the feature clearly
- Explain the use case
- Consider implementation approach
- Note similar existing features

## Communication

- **Issues**: GitHub Issues for bugs and features
- **Discussions**: GitHub Discussions for questions
- **PRs**: GitHub Pull Requests for code review

## Recognition

Contributors are acknowledged in:
- GitHub contributors page
- Release notes
- Project documentation

## Code of Conduct

- Be respectful and inclusive
- Welcome new contributors
- Focus on constructive feedback
- Follow community guidelines

## Getting Help

- Read existing documentation
- Search existing issues and discussions
- Ask questions in GitHub Discussions
- Review similar PRs for patterns
