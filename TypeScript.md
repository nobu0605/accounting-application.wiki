## This type
If you encounter this error, you need to define a type for `this`.  
`'this' implicitly has type 'any' because it does not have a type annotation.  TS2683`  

https://stackoverflow.com/questions/41944650/this-implicitly-has-type-any-because-it-does-not-have-a-type-annotation

***

## Event type  
https://qiita.com/Takepepe/items/f1ba99a7ca7e66290f24

***
## Object key  
https://qiita.com/tktcorporation/items/051bb03bb4d72930d8e9  

`type State = {`  
  `response: any;`  
  `loginInput: {`  
    `password: string;`  
    `email: string;`  
    `[key: string]: any;`  
  `};`
`};`


***
## __REDUX_DEVTOOLS_EXTENSION_COMPOSE__ type
https://stackoverflow.com/questions/52800877/has-anyone-came-across-this-error-in-ts-with-redux-dev-tools-property-redux


***
## History type. 
https://qiita.com/taneba/items/b50078e1ac9d1971d413


***
## If you use injectIntl, you have to use WrappedComponentProps as a type.  
https://python5.com/q/cqtvdmtn