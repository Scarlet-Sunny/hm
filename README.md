# HM e-Portfolio

## GitHub Pages 배포
1. 저장소에 `index.html`과 `images/hm-hero.png`를 업로드합니다.
2. GitHub 저장소의 **Settings → Pages**로 이동합니다.
3. Build and deployment에서 **Deploy from a branch**를 선택합니다.
4. Branch를 `gh-pages`, 폴더를 `/ (root)`로 지정하고 Save를 누릅니다.
5. `gh-pages` 브랜치 루트에 `index.html`이 있어야 합니다.

## 수정 방법
- 기본 소개/메뉴/섹션: `index.html`의 HTML 영역을 수정합니다.
- 색상/레이아웃: 상단 `<style>`의 `:root` 변수 및 CSS를 수정합니다.
- 수영 기록: 하단 JavaScript의 `swimmingRecords` 배열에 항목을 추가/수정합니다.
- 이미지: `images/hm-hero.png`를 교체하거나 HTML의 이미지 경로를 변경합니다.

## 참고
Word 문서의 표에서 종목·등위·기록의 연결이 불명확한 일부 행은 임의로 해석하지 않았습니다.
