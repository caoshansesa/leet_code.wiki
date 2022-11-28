## UML

https://www.visual-paradigm.com/guide/uml-unified-modeling-language/uml-class-diagram-tutorial/

## sequence diagram

```
title Home Work


Main->Account:Create class object
personal_contact-->Account:set_personal_infomation
bank_information-->Account:set_bank_information
crypto-->Account:update crypto type and amount
Account-->Main:Finish initialazation of Account
Main-->transaction:call buy_cropto
transaction-->Account:update crypto type, value, amount, current_balance per this transaction
Main-->transaction: call sell_crypto 
transaction-->Account:update crypto type, value, amount, current_balance per this transaction

```