## Overview

![surveys-preview](https://user-images.githubusercontent.com/98504939/227277111-edf5c391-d0b0-464f-9061-df2e3bd975b1.gif)

### 1. 기본 컨셉

1. surveys를 수정하기 위한 엔드포인트는 PUT surveys 입니다.
2. 데이터 형태는 처음부터 요청 스키마에 맞춰둡니다.
3. 데이터는 전역 상태로 관리합니다.
4. UI에서 데이터를 수정하면, 수정사항을 전역 데이터에 반영합니다.
5. 뷰에 렌더링하는 것은 항상 전역 데이터를 파싱한 결과입니다.

### 2. PUT surveys 요청 스키마 타입 (= 전역 데이터 형태)

```typescript
// src/@types/api/surveys.d.ts
declare namespace RequestSurveys {
    type Put = SurveyType[];
}
```

```typescript
// src/@types/client/models.d.ts
type SurveyType = {
    instruction: string;
    description: string;
    isLinked: boolean;
    questionType: string;
    commonChoices: ChoiceType[] | null;
    questions: QuestionType[];
};

type QuestionType = {
    number: number;
    content: string;
    choices: ChoiceType[] | null;
};

type ChoiceType = {
    number: number;
    content: string | null;
    isDescriptive: boolean;
    descForm: string | null;
};
```

### 3. 데이터 모델

Survey, Question, Choice 세가지의 데이터 모델을 사용합니다.  
각 모델에는 이니셜라이징을 위한 메소드들과 setFromServerData 메소드가 있습니다.

이 중 setFromServerData는,  
서버로부터 받은 기존 surveys 데이터를 다시금 요청 스키마에 맞춰 파싱하기 위해 사용합니다.

또한, 각 모델에는 `[immerable] = true` 라인이 있는데,  
Class의 인스턴스를 immer로 다루기 위한 것입니다.

## 1. 전역 데이터 및 변경 로직

```typescript
// src/atoms/surveysAtom.ts
import { Choice, Question, Survey } from '@models';

export const surveysAtom = atom<RequestSurveys.Put | null>([]);

export const addSurveyAtom = atom(
    ...
);

export const removeSurveyAtom = atom(
    ...
);

export const writeSurveyInstructionAtom = atom(
    ...
);

export const writeSurveyDescriptionAtom = atom(
    ...
);

export const writeQuestionNumberAtom = atom(
    ...
);

export const writeQuestionContentAtom = atom(
    ...
);

export const addQuestionAtom = atom(
    ...
);

export const removeQuestionAtom = atom(
    ...
);

export const writeChoiceNumberAtom = atom(
    ...
);

export const writeChoiceContentAtom = atom(
    ...
);

export const addChoiceAtom = atom(
    ...
);

export const removeChoiceAtom = atom(
    ...
);

export const writeCommonChoiceNumberAtom = atom(
    ...
);

export const writeCommonChoiceContentAtom = atom(
    ...
);

export const addCommonChoiceAtom = atom(
    ...
);

export const removeCommonChoiceAtom = atom(
    ...
);

export const addNumberDescFormAtom = atom(
    ...
);

export const addStringDescFormAtom = atom(
    ...
);

export const addStaticDescFormAtom = atom(
    ...
);

export const eraseDescFormAtom = atom(
    ...
);

export const toggleChoiceIsDescriptiveAtom = atom(
    ...
);

export const setSurveysFromServerDataAtom = atom(
    ...
);

export const resetSurveysAtom = atom(
    ...
);

export const toggleSurveyIsLinkedAtom = atom(
    ...
);
```

## 2. 데이터 모델

### 1. Survey 모델 (src/models/survey.ts)

#### 1. Interface

```typescript
// @types/api/client/models.d.ts
type SurveyType = {
    instruction: string;
    description: string;
    isLinked: boolean;
    questionType: string;
    commonChoices: ChoiceType[] | null;
    questions: QuestionType[];
};
```

#### 2. Class

```typescript
// src/models/survey.ts
import { immerable } from 'immer';
import { QuestionTypes } from '@constants';
import { Choice, Question } from '@models';

export class Survey implements SurveyType {
    [immerable] = true;

    instruction = '';
    description = '';
    isLinked = false;
    questionType: ValueOf<typeof QuestionTypes>;
    commonChoices: ChoiceType[] | null = null;
    questions: QuestionType[] = [
        {
            number: 1,
            content: '질문1',
            choices: null,
        },
    ];

    constructor(questionType: ValueOf<typeof QuestionTypes>) {
        ...
    }

    initializeLikert() {
        ...
    }

    initializeShortAnswer() {
        ...
    }

    initializeSelect() {
        ...
    }

    initializeExtent() {
        ...
    }

    initializeLongAnswer() {}

    setFromServerData(survey: ResponseSurveyType) {
        ...
    }
}
```

### 2. Question 모델 (src/models/question.ts)

#### 1. Interface

```typescript
// @types/api/client/models.d.ts
type QuestionType = {
    number: number;
    content: string;
    choices: ChoiceType[] | null;
};
```

#### 2. Class

```typescript
// src/models/question.ts
import { immerable } from 'immer';
import { QuestionTypes } from '@constants';
import { Choice } from '@models';

export class Question implements QuestionType {
    [immerable] = true;

    number: number;
    content: string;
    choices: ChoiceType[] | null = null;

    constructor(idx: number) {
        ...
    }

    setFromServerData(
        question: ResponseQuestionType,
        questionType: ValueOf<typeof QuestionTypes>
    ) {
        ...
    }
}
```

### 3. Choice 모델 (src/models/choice.ts)

#### 1. Interface

```typescript
// @types/api/client/models.d.ts
type ChoiceType = {
    number: number;
    content: string | null;
    isDescriptive: boolean;
    descForm: string | null;
};
```

#### 2. Class

```typescript
// src/models/choice.ts
import { immerable } from 'immer';
import { QuestionTypes } from '@constants';

export class Choice implements ChoiceType {
    [immerable] = true;

    number: number;
    content: string | null;
    isDescriptive = false;
    descForm: string | null = null;

    constructor(
        idx: number,
        questionType: ValueOf<typeof QuestionTypes>,
        isCommonChoice: boolean
    ) {
        ...
    }

    initializeDescriptiveChoice() {
        ...
    }

    setFromServerData(choice: ResponseChoiceType) {
        ...
    }
}
```
