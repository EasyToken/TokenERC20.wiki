## English
We generate a library from the erc20 interface in java for further use in the application.

Contains:       
* tokenName
* tokenSymbol
* totalSupply
* tokendecimals
* function balanceOf
* function transfer

## RUSSIAN
Генерируем из интерфейса ERC20 в java библиотеку, для последующего использования в приложении.

Содержит:
* Название токена
* Символ токена
* Общий баланс токенов
* Десятичное число
* Функция проверки баланса
* Функцию передачи токенов

Result [here](https://github.com/EasyToken/TokenERC20/tree/master/Java_lib)

`solc ERC20.sol --bin --abi --optimize -o convert/`

`web3j solidity generate convert/TokenERC20.bin convert/TokenERC20.abi -o convert/ -p ru.example.token`