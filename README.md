# b0jun.github.io

Jekyll 기반 이력서 사이트입니다. `main` 브랜치에 push하면 GitHub Pages가 빌드해 https://b0jun.github.io/ 에 배포합니다.

## 로컬 실행

Ruby 버전은 `.ruby-version`(3.3.6)에 고정되어 있습니다. rbenv 등 버전 관리자로 맞춘 뒤 실행합니다.

```bash
bundle install
bundle exec jekyll serve --livereload
```

- http://127.0.0.1:4000 에서 확인할 수 있습니다.
- `_config.yml`을 수정하면 서버를 재시작해야 반영됩니다.

## 구조

- 이력서 내용: `_data/*.yml`
- 섹션 노출 여부·기본 정보: `_config.yml`
- 레이아웃: `_layouts/resume.html`, 스타일: `_sass/`
