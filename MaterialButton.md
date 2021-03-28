## Usage

버튼은 사용자가 할 수 있는 여러 동작들을 전달합니다.

### Principle

- 버튼은 작업을 트리거 할 수 있음을 나타내야 합니다.
- 버튼은 다른 요소들 사이에서 쉽게 찾을 수 있어야 합니다.
- 버튼의 동작과 상태는 명확해야 합니다.

### ButtonType

| type                                    | description                                                  |
| --------------------------------------- | ------------------------------------------------------------ |
| Text button <br />(low emphasis)        | 텍스트 버튼은 일반적으로 덜 중요한 작업에 사용됩니다.        |
| Outlined button <br />(medium emphasis) | 아웃라인 버튼은 윤곽선으로 텍스트 버튼보다 더 강조하는데 사용됩니다. |
| Contained button <br />(high emphasis)  | 이 버튼은 색상 채우기와 그림자를 사용하기에 더 강조됩니다.   |
| Toggle button                           | 토글 버튼은 레이아웃과 간격을 사용하여 일련의 작업을 그룹화합니다. 다른 버튼 유형보다 덜 사용됩니다. |



<br/>



## [Anatomy](https://material.io/components/buttons#anatomy)

### Text button

- 텍스트 레이블
- 아이콘 (선택)

### Outlined button

- 텍스트 레이블
- 컨테이너
- 아이콘 (선택사항)

### Contained button

- 텍스트 레이블
- 컨테이너
- 아이콘 (선택사항)

### Toggle

- 컨테이너
- 아이콘 (선택)

### Text label

텍스트 버튼과 포함된 버튼은 사용자가 버튼을 누를 때 발생하는 동작을 설명하는 텍스트 레이블을 사용합니다. 텍스트 레이블을 사용하지 않는 경우 버튼의 기능을 나타내는 아이콘이 있어야 합니다.

기본적으로 마테리얼은 대문자 버튼 텍스트 레이블을 사용합니다. 이것은 텍스트 레이블을 주변 텍스트와 구별하기 위한 것입니다. 만약 대문자를 사용하지 않는 경우, 색상, 크기 또는 배치와 같은 다른 특성을 찾아 구별해야 합니다.



<br/>



## [Hierarchy and placement](https://material.io/components/buttons#hierarchy-and-placement)

### Hierarchy

#### 눈에 잘 띄는 버튼 하나

레이아웃에는 다른 버튼이 덜 중요하다는 것을 명확히 하는 눈에 잘 띄는 버튼 하나를 포함해야 합니다. **high emphasis button**은 가장 주의를 집중시킵니다.

#### 그 외 버튼들

앱은 레이아웃에 한 번에 두 개 이상의 버튼을 표시할 수 있으므로 높은 강조 버튼은 덜 중요한 작업을 수행하는 중간 or 낮은 강조 버튼과 함께 표시 될 수 있습니다. 여러 버튼을 사용할 때 **한 버튼의 사용 가능한 상태가 다른 버튼의 비활성화된 상태처럼 보이지 않는지 확인** 해야 합니다.

### Placement

여러 버튼 유형을 사용하여 다양한 강조 수준을 표현할 수 있습니다.

- 하단 라인에서 여러 버튼을 사용할 때 텍스트 버튼 옆에 포함된 버튼을 배치하여 더 중요한 작업을 표시합니다.
- 만약 여러 버튼을 사용할 때라면 윤곽선 버튼 or 텍스트 버튼 옆에 포함된 버튼을 위치시킨다. (텍스트 버튼 옆에 윤곽선 버튼도 가능합니다. 
- 포함된 버튼 2개를 나란히 배치하지 않도록 합니다.
- 나란히 버튼을 배치할 경우 다른 버튼 아래에 버튼을 배치하지 않도록 합니다.



<br/>



## [Text button](https://material.io/components/buttons#text-button)

텍스트 버튼은 보통 대화상자 (dialog), 카드 에서 사용됩니다.
카드에서 텍스트 버튼은 카드 컨텐츠를 강조하는데 도움이 됩니다. (스낵바, 이미지 배경 등)

### Text label

버튼의 텍스트 레이블은 사용자가 버튼을 터치 할 때 수행되는 작업을 전달하기 때문에 버튼에서 가장 중요한 요소입니다.

> **주의**
> 버튼 텍스트 레이블은 다른 요소와 구별되어야 합니다. 텍스트 레이블이 완전히 대문자로 표시되지 않은 경우 다른 텍스트와 구별되도록 다른 색상, 스타일 또는 레이아웃을 사용해야 합니다.

> **경고**
> 너무 긴 텍스트 레이블은 피해야 합니다. 간결할 것!!

### Placement

텍스트 버튼은 종종 표시되는 컴포넌트와 연결하기 위해 카드 및 대화 상자 (dialog)와 같은 포함된 컴포넌트에 임베디드됩니다. 텍스트 버튼에는 컨테이너가 없기 때문에 산만하지 않습니다.

컨테이너가 없으면 대화 텍스트와 작업을 통합하는데 도움이 되기에 대화 상자(dialog)는 텍스트 버튼을 사용합니다. 왼쪽에서 오른쪽으로 스크립트를 작성하려면 텍스트 버튼을 오른쪽 가장자리에 맞춥니다.

텍스트 버튼은 카드 컨텐츠에서 산만함을 최소화합니다.

### States

텍스트 버튼은 다양한 배경 앞에 배치할 수 있습니다. 버튼이 상호 작용할 때까지 해당 컨테이너는 표시되지 않습니다.

접근성을 유지하기 위해 마테리얼 디자인은 상태에서 사용하는 색상 오버레이에 대한 기본 불투명도 값을 제공합니다. 브랜드는 색 구성표에 맞게 불투명도 값을 조정할 수 있습니다.

![](./img/textButtonState.png)



<br/>



## [Outlined button](https://material.io/components/buttons#outlined-button)

Outlined button은 중간 강조 버튼입니다. 



### Container

Outlined button은 텍스트 레이블 주위에 선을 표시합니다. 이 선은 다양한 방식으로 표현할 수 있습니다.

- 왼쪽, 오른쪽에 16dp 패딩을 사용하여 버튼의 너비를 텍스트 라벨의 크기로 설정합니다.
- 버튼의 상대적 위치를 반응형 레이아웃 그리드로 설정합니다. 

기본 상태에서 Outlined button은 선이 있고 채우기가 없도록 표시해야 합니다. 

| check   | description                                                  |
| ------- | ------------------------------------------------------------ |
| Do      | Outlined button 버튼의 너비는 텍스트길이에 맞게 동적으로 설정합니다. |
| Don't   | Outlined button 버튼의 너비는 텍스트 길이보다 짧아서는 안됩니다. |
| Caution | 이미지 앞에 Outlined button를 사용할 때 텍스트를 구분합니다. <br />Outlined button의 글자를 쉽게 읽을 수 있는 이미지색이 필요하다. |



### States

다양한 배경 위에 Outlined button를 배치할 수 있습니다. 
컨테이너는 투명하며 버튼이 상호작용할 때까지 색상이 표시되지 않습니다. 

접근성을 유지하기 위해 마테리얼 디자인은 상태에서 사용하는 색상 오버레이에 대한 기본 불투명도 값을 제공합니다.
브랜드는 색 구성표에 맞게 불투명도 값을 조정할 수 있습니다.

![](./img/outlinedButtonState.png)



<br/>



## [Contained Button](https://material.io/components/buttons#contained-button)

contained button은 강한 강조를 하며 입체적 표시, 채우기를 통해 구별됩니다. 



### Container

contained button은 텍스트 레이블 주위에 컨테이너를 표시합니다. 컨테이너는 다양한 방식으로 표현될 수 있습니다.

- 컨테이너 너비를 왼쪽과 오른쪽에 16dp 패딩을 사용하여 텍스트 라벨의 크기를 설정합니다.
- [반응형 레이아웃 그리드에](https://material.io/design/layout/responsive-layout-grid.html#columns-gutters-and-margins) 대한 컨테이너의 상대적 위치, 컨테이너 너비를 설정할 수 있습니다.
- 주변요소와 명확하게 구별되는 텍스트 레이블은 대소문자로 작성가능합니다.

contained button은 컨테이너를 단색으로 표시해야 합니다.

| Check | Description                                                  |
| ----- | ------------------------------------------------------------ |
| Do    | 버튼 컨테이너의 너비는 텍스트 레이블에 맞게 동적으로 설정됩니다. |
| Don't | 버튼 컨테이너의 너비는 텍스트보다 좁아서는 안됩니다.         |



### ICon

contained button은 작업을 명확히 하고 버튼에 주의를 환기 시키기 위해 텍스트 레이블 옆에 아이폰을 배치 할 수 있습니다.

| Check | Description                                                  |
| ----- | ------------------------------------------------------------ |
| Do    | 의미를 명확하게 전달하는 아이콘을 사용합니다                 |
| Don't | contained button의 중앙에 아이콘과 텍스트를 수직으로 정렬하지 않습니다.<br />같은 버튼에 2개의 아이콘을 사용하지 않습니다. |



### Shadow & elevation

높은 고도의 버튼은 일반적으로 디자인에서 더 눈에 띄게 나타납니다. 즉, 가시성이 증가합니다. 
누르면 상승된 버튼이 올라가고 컨테이너에 터치 피드백이 표시됩니다.

![](./img/buttonElevation.png)



### States

버튼 컨테이너 채우기 색상에 권장되는 불투명도 값은 [[여기]](https://material.io/design/interaction/states.html#usage) 를 참고합니다.
브랜드의 색상 팔레트에 맞게 버튼의 오버레이 값을 변경할 수 있습니다.

![](./img/containedButtonState.png)





<br/>

## [Specs](https://material.io/components/buttons#specs)

![](./img/buttonSpec.png)





## [Theming](https://material.io/components/buttons#theming)

### Crane Material theme ([link](https://material.io/design/material-studies/crane.html))

![](./img/craneButton.png)

#### Color

Crane's button 들은 컨테이너, 텍스트 엘리먼트에 커스텀 칼라를 사용한다. 

![](./img/craneButtonColor.png)



| Element   | Category   | Attribute          | Value             |
| --------- | ---------- | ------------------ | ----------------- |
| Container | Primary    | Color<br />Opacity | #5C1349<br />100% |
| Text      | On Primary | Color<br />Opacity | #FFFFFF<br />100% |



<br/>



#### Typography

Crane's button 들은 버튼 텍스트에 커스텀 타이포그래피를 사용한다. 

![](./img/craneButtonText.png)



| Element | Category | Attribute                              | Value                                       |
| ------- | -------- | -------------------------------------- | ------------------------------------------- |
| Text    | Button   | Typeface<br />Font<br />Size<br />Case | Raleway<br />SemiBold<br />14<br />All caps |



<br/>



#### Shape

Crane's button 컨테이너들은 커스텀 코너 모양을 가진다. (50% radius)
Crane buttons 들은 small component shape category에 있으며 커스텀 사이즈를 사용한다.

![](./img/craneButtonShape.png)



| Element   | Category  | Attribute        | Value            |
| --------- | --------- | ---------------- | ---------------- |
| Container | Override* | Family<br />Size | Rounded<br />50% |















































