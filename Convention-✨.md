## Commit Message Convention 

Tag Name | Description
-- | --
[Feat] | 새로운 기능을 추가
[Fix] | 버그 수정
[Design] | CSS 등 사용자 UI 디자인 변경
[!BREAKING CHANGE] | 커다란 API 변경의 경우
[!HOTFIX] | 급하게 치명적인 버그를 고쳐야하는 경우
[Style] | 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우
[Refactor] | 프로덕션 코드 리팩토링
[Comment] | 필요한 주석 추가 및 변경
[Docs] | 문서 수정
[Test] | 테스트 코드, 리펙토링 테스트 코드 추가, Production Code(실제로 사용하는 코드) 변경 없음
[Chore] | 빌드 업무 수정, 패키지 매니저 수정, 패키지 관리자 구성 등 업데이트, Production Code 변경 없음
[Rename] | 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
[Remove] | 파일을 삭제하는 작업만 수행한 경우

## Naming Convention
TYPE | EXAMPLE
-- | --
상수(Constant) | SCREAMING_SNAKE_CASE (MAX_VALUE, API_URL)
Boolean 변수 | is접두사 (isActive)
일반 변수 | camelCase 사용 (userName, itemList)
배열 | 복수형 사용 (users, items)
객체 | 단수형 사용 (user, item)
이벤트 핸들러 | handle 접두사 (handleSubmit)
비동기 함수 | fetch 접두사 (fetchDat)
타입스크립트 | type

## Tailwind 

|순서|의미|대표되는 속성|
|:---:|:---:|:---|
|1|레이아웃|display,  visibility, overflow, float, clear, position, top, right, bottom, left, z-index|
|2|BOX|width, height, margin, padding, border|
|3|배경|background|
|4|폰트|font, color, letter-spacing, text-align, text-decoration, text-indent, vertical-align, white-space|
|5|기타|위에 언급되지 않은 나머지 속성들로 폰트의 관련 속성 이후에 선언하며, 기타 속성 내의 선언 순서는 무관함|


## import 
| 순서 | 항목 | 예시 |
|:---:|:---:|:---:|
| 1 | React, Next.js, 그리고 다른 외부 라이브러리 | `import React from 'react';` |
| 2 | `@/`로 시작하는 내부 모듈 (hooks, stores 등) | `import useAuth from '@/hooks/useAuth';` |
| 3 | `@common/`으로 시작하는 공통 컴포넌트 | `import Button from '@common/Button';` |
| 4 | `@images/`로 시작하는 이미지 파일 | `import Logo from '@images/logo.png';` |
| 5 | 상대 경로 import | `import utils from '../utils';` |
| 6 | CSS 파일 | `import styles from './Button.module.css';` |
| 7 | 사이드 이펙트 import | `import 'styles/global.css';` |
| 8 | 타입과 상수 파일 | `import { UserType } from '@/types';` |

