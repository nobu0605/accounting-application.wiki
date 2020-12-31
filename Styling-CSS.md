## Reactの初期設定でheightが正しく設定されていない。  
public/basic.cssを追加して、public/index.htmlから読み込ませた。  

`html,`  
`body,`  
`#root,`  
`.app {`  
  `height: 100%;`  
  `min-height: 100vh;`  
`}`

***
## Semantic UI
After install, import the minified CSS file in your app's entry file:  
App.js  
`import 'semantic-ui-css/semantic.min.css'`  
https://react.semantic-ui.com/usage

***
## Class name
Outside  
  
wrapper  
container  
section  
  
Inside

***
## How to remove the arrow of the select box.  
-webkit-appearance: none;  
https://gray-code.com/html_css/change-design-for-pulldown-menu/