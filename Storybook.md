# Storybook



```sh
// 이미 cra 프로젝트가 있다면 생략
npx create-react-app storybook-project

// 스토리북 세팅
npx sb init
```



스토리북을 설치하면 `.storybook`, `stories` 폴더가 생성됩니다.

`.storybook` 폴더에는 스토리북의 설정 관련 코드가 생성되어 있습니다. 

`stories` 폴더에는 스토리북 예시 코드가 생성됩니다.



버튼 컴포넌트 예시인 `src/stories/Button.js`  를 참고합니다..

```javascript
import React from 'react';
import PropTypes from 'prop-types';
import './button.css';

/**
 * Primary UI component for user interaction	<= 이대로 설명이 들어갑니다
 */
export const Button = ({ primary, backgroundColor, size, label, ...props }) => {
  const mode = primary ? 'storybook-button--primary' : 'storybook-button--secondary';
  return (
    <button
      type="button"
      className={['storybook-button', `storybook-button--${size}``, mode].join(' ')}
      style={backgroundColor && { backgroundColor }}
      {...props}
    >
      {label}
    </button>
  );
};


// 아래의 주석들에 각 prop에 대한 설명이 들어갑니다.
Button.propTypes = {
  /**
   * Is this the principal call to action on the page?
   */
  primary: PropTypes.bool,
  /**
   * What background color to use
   */
  backgroundColor: PropTypes.string,
  /**
   * How large should the button be?
   */
  size: PropTypes.oneOf(['small', 'medium', 'large']),
  /**
   * Button contents
   */
  label: PropTypes.string.isRequired,
  /**
   * Optional click handler
   */
  onClick: PropTypes.func,
};

Button.defaultProps = {
  backgroundColor: null,
  primary: false,
  size: 'medium',
  onClick: undefined,
};

```



스토리북을 사용하기 위해 작성된 코드

`src/stories/Button.stories.js`

```javascript
import React from 'react';

import { Button } from './Button';

// 스토리북 기본 설정
export default {
  title: 'Example/Button',	// 그룹 / 컴포넌트 이름
  component: Button,
  argTypes: {
    // props에서 backgroundColor의 컨트롤을 color로 사용
    backgroundColor: { control: 'color' },	
  },
};

// args가 렌더링에 어떻게 사용되는지에 대한 템플릿을 만듭니다.
const Template = (args) => <Button {...args} />;

// 각각의 스토리는 해당 탬플릿을 재사용합니다.
export const Primary = Template.bind({});
Primary.args = {
  primary: true,
  label: 'Button',
};

export const Secondary = Template.bind({});
Secondary.args = {
  label: 'Button',
};

export const Large = Template.bind({});
Large.args = {
  size: 'large',
  label: 'Button',
};

export const Small = Template.bind({});
Small.args = {
  size: 'small',
  label: 'Button',
};

```

