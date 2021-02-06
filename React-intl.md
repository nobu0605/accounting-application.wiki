## If you use a variable with react-intl, you need to define it like this.  
${this.props.intl.formatMessage(　  
          { id: 'common.deleteAccount' },  
          {　  
            defaultMessage: '勘定科目 {accountName} を本当に削除しますか?',　  
            values: { accountName: accountName },　  
          }　  
)}　  
https://stackoverflow.com/questions/50151624/how-to-use-placeholder-with-intl-formatmessage