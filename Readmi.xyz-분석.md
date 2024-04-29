# Readmi.xyz 분석

[Readme | Your Readme Builder](https://readmi.xyz/)
[readmi](https://github.com/starc007/readmi)

### **🧐 특징**

- 기존 템플릿 편집 및 다운로드
- 미리 작성된 섹션 추가
- 파일 다운로드 또는 복사
- 태그를 사용하여 Readme 생성

### **🧑🏻‍💻 기술 스택**

- [React](https://reactjs.org/)
- [TypeScript](https://www.typescriptlang.org/)
- [Tailwind CSS](https://tailwindcss.com/)
- [React MD Editor](https://github.com/uiwjs/react-md-editor)

### 소스코드 살펴보기

/**package.json**

```json
... 

dencies": {
    "@uiw/react-md-editor": "^3.19.3",
    "i": "^0.3.7",
    "npm": "^9.1.1",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-ga4": "^2.0.0",
    "react-helmet": "^6.1.0",
    "react-hot-toast": "^2.4.0",
    "react-icons": "^4.6.0",
    "react-router-dom": "^6.4.3",
    "react-tooltip": "^4.4.3"
  },
  ...
```

### 페이지

- `index`
    - 메인페이지
    - /create /sponsor 로 이동하는 버튼 있음
    - 결과 이미지..?
- `editor`
    - react-helmet으로 seo 설정
    - 사이드 바 [sections](https://www.notion.so/Readmi-xyz-4d71e5135cf241fba073de81729681c9?pvs=21)
    - MDEditor
    - MDEditor.Markdown
        
    **MDEditor.Markdown**은 **@uiw/react-md-editor** 라이브러리의 일부입니다. 이 라이브러리는 React 애플리케이션에서 마크다운 에디터 기능을 제공하는 외부 패키지로, 사용자가 마크다운 형식의 텍스트를 쉽게 입력하고 렌더링할 수 있게 해줍니다.
        
    - nav 
    - download , copy 버튼
```js
const __markdownDownload = () => {
  if (value.length <= 0) {
    toast.error("Please write something to download");
    return;
  }

  const element = document.createElement("a");
  const file = new Blob([value], { type: "text/plain" });
  element.href = URL.createObjectURL(file);
  element.download = "README.md";
  
  document.body.appendChild(element); // Required for this to work in FireFox
  element.click();
};

const __markdownCopy = () => {
  if (value.length <= 0) {
    toast.error("Please write something to copy");
    return;
  }

  navigator.clipboard.writeText(value);
  toast.success("Copied to clipboard");
};

{location.pathname === "/editor" && (
  <>
    <button
      onClick={__markdownCopy}
      data-tip="Copy to clipboard"
      data-for="tool-tip"
      className="md:px-4 md:h-10 h-9 px-3 text-white bg-white/5 rounded-lg hover:text-green-400 transition-all duration-200"
    >
      <RiFileCopy2Fill size={20} />
    </button>
    
    <button
      onClick={__markdownDownload}
      data-tip="Download"
      data-for="tool-tip"
      className="md:px-4 md:h-10 h-9 px-3 text-white bg-blue-600 rounded-lg"
    >
      <BiDownload size={20} />
    </button>
    
    <ReactTooltip
      place="bottom"
      effect="solid"
      type="light"
      id="tool-tip"
    />
  </>
)}

```    
    
- `templates`
    - readme 예시 템플릿 다운로드
- `generateReadme`
    - 원하는 태그들을 선택하고 generate 버튼을 클릭하면 /editor 페이지로 이동

### 공통

- 레이아웃
    - nav
    - sections
        - 사이드 바
        - EditorContext 라는 usecontext hook으로 상태관리
    - SEO
        - react-helmet으로 seo 설정하는거

