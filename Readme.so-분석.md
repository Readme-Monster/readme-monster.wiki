# Readme.so 분석
[readme.so](https://readme.so/)

### **🧐 특징**

- drag & drop 편집 기능
- reset & delete 기능
- 작성된 섹션 및 새로운 섹션 추가 기능
- 섹션 검색 기능
- Preview 기능
- 마크다운 문법으로 작성한 소스 복사 기능
- 완성된 [README.md](http://readme.md/) 파일 다운로드 기능

### **🧑🏻‍💻 기술 스택**

- [Next.js](https://nextjs.org/)
- [TailwindCSS](https://tailwindcss.com/)
- [dnd kit](https://dndkit.com/)
- [react-markdown](https://github.com/remarkjs/react-markdown)

### 📁 **사용 라이브러리**

- dnd-kit
    - drag & drop 정렬 리스트 ****구현에 사용한 라이브러리
    - @dnd-kit/core
    - @dnd-kit/modifiers
    - @dnd-kit/sortable
    - @dnd-kit/utilities
        [Overview | @dnd-kit – Documentation](https://docs.dndkit.com/)
        [React Drag And Drop (dnd-kit) | Beginners Tutorial](https://www.youtube.com/watch?v=dL5SOdgMbRY)
        
        ```jsx
        import {
          closestCenter,
          DndContext,
          KeyboardSensor,
          MouseSensor,
          TouchSensor,
          useSensor,
          useSensors,
        } from '@dnd-kit/core'
        import { restrictToVerticalAxis } from '@dnd-kit/modifiers'
        import { arrayMove, SortableContext, sortableKeyboardCoordinates } from '@dnd-kit/sortable'
        
        ...
        
        const sensors = useSensors(
            useSensor(MouseSensor),
            useSensor(TouchSensor),
            useSensor(KeyboardSensor, {
              coordinateGetter: sortableKeyboardCoordinates,
            })
        )
        
        const handleDragEnd = (event) => {
           const { active, over } = event
           if (active.id !== over.id) {
             setSelectedSectionSlugs((sections) => {
               const oldIndex = sections.findIndex((s) => s === active.id)
               const newIndex = sections.findIndex((s) => s === over.id)
        
               return arrayMove(sections, oldIndex, newIndex)
             })
           }
         }
        
        ...
        
        <DndContext
          sensors={sensors}
          collisionDetection={closestCenter}
          onDragEnd={handleDragEnd}
          modifiers={[restrictToVerticalAxis]}
        >
          <SortableContext items={selectedSectionSlugs}>
           {
             (pageRefreshed || addAction
                ? (selectedSectionSlugs = [...new Set(selectedSectionSlugs)])
               : ' ',
              selectedSectionSlugs.map((s) => {
                const template = getTemplate(s)
                if (template) {
                 return (
                   <SortableItem
                     key={s}
                     id={s}
                     section={template}
                     focusedSectionSlug={focusedSectionSlug}
                     setFocusedSectionSlug={setFocusedSectionSlug}
                     onDeleteSection={onDeleteSection}
                     onResetSection={onResetSection}
                    />
                  )
                }
              }))
            }
          </SortableContext>
        </DndContext>
        ```
    
- monaco-editor
    - editor 영역 구현에 사용한 라이브러리
    [microsoft/monaco-editor](https://github.com/microsoft/monaco-editor)
        
    - monaco-editor vs react-markdown-editor
    [monaco-editor vs react-markdown-editor](https://npmtrends.com/monaco-editor-vs-react-markdown-editor)

- react-markdown
    - preview 영역 구현에 사용한 라이브러리
        
        ```jsx
        ...
        
        <ReactMarkdown
          plugins={[gfm]}
          children={markdown}
          renderers={{
            link: (props) => (
              <a href={props.href} target="_blank">
                {props.children}
              </a>
            ),
          }}
        />
        
        ...
        ```
        
    

### 🛠 참고할 만한 기술

- 복사하기 버튼
    
    ```jsx
    const textAreaRef = useRef(null)
    const [copySuccess, setCopySuccess] = useState(false)
    
    const copyToClipBoard = (e) => {
       textAreaRef.current.select()
       document.execCommand('copy')
       e.target.focus()
       setCopySuccess(true)
       setTimeout(() => {
         setCopySuccess(false)
       }, 3000)
    }
      
    ...
      
     <button
       className="absolute top-0 right-7 focus:outline-none"
       type="button"
       aria-label={!copySuccess ? 'To Copy' : 'Copied Success'}
       onClick={copyToClipBoard}
     >
       {!copySuccess ? (
         <svg
           xmlns="http://www.w3.org/2000/svg"
           className="h-6 w-6 hover:text-emerald-500 focus:outline-none"
           fill="none"
           viewBox="0 0 24 24"
           stroke="currentColor"
         >
           <path
             strokeLinecap="round"
             strokeLinejoin="round"
             strokeWidth={2}
             d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2"
           />
         </svg>
       ) : (
         <svg
           xmlns="http://www.w3.org/2000/svg"
           className="h-6 w-6 text-emerald-500 focus:outline-none"
           fill="none"
           viewBox="0 0 24 24"
           stroke="currentColor"
         >
           <path
             trokeLinecap="round"
             strokeLinejoin="round"
             strokeWidth={2}
             d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4"
            />
          </svg>
       )}
     </button>
    ```