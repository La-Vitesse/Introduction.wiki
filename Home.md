Welcome to the Introduction wiki!

For a simple understanding of how La-Vyf Protocol functions:
1.	The borrowing trader’s contract calls our La-Vyf contract, requesting a loan of a certain amount of a reserve.
2.	After some sanity checks, our La-Vyf Protocol transfers the requested amount of the reserve from our LiquidityVault to the trader’s contract, then calls executeOperation() on the trader’s contract (or another contract that is specified as the _receiver).
3.	The trader’s contract, now holding the loan amount, executes any arbitrary operation in its code. When the code has finished, the trader transfers the loaned amount of reserve back to our LiquidityVault.
4.	Our La-Vyf contract compares the balance of the reserve before and after the code execution, ensuring that the balance of the reserve is exactly the same as before plus the loan fee. 
o	If the balance of the reserve before and after the code execution is correct, then the La-Vyf Protocol function continues to completion.
o	If the balance of the reserve after the code execution is incorrect, then the function reverts, undoing any state changes the contract made.
5.	All of the above happens in 1 transaction (hence in a single block).
