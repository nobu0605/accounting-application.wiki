## I separated from each component to the Presentational and Container component.
https://qiita.com/tuttieee/items/a3ca7d9d415049d02d60

***
## I use redux-actions.
https://qiita.com/putan/items/49d3003cb0210f0557b2

## React lifecycle  
I had to add below codes to HeaderWrapper in order to wait fetching user data.  
if (user.isUserDataFetching) {  
 return <Loading isDataFetching={this.props.user.isUserDataFetching} />;  
}  