# This wiki will show you how to use all features of the mod.

## The features
* An effective economy based upon the long-standing system of diamonds as currency.
* A Simple shopping system that uses signs and chests.

### The Diamond Bank
This section covers all of the Diamond Bank Commands and what they do.
***
/Diamond Bank Balance
This command is used to view your current balance, the balance will always be shown in terms of diamonds and not diamond blocks.

/Diamond Bank Deposit
For this command to work you need to be holding either diamonds or diamond blocks in your main hand.
The Command will automatically count the diamonds and will also count and effectively convert diamond blocks into diamonds.
Once Ran you will get a message telling you how many diamonds you have deposited and what your new balance is.

/Diamond Bank Withdraw {Amount}
Making sure you type a whole number in where the {Amount} is, The Diamond Bank will check your balance to see if you have the funds,
As long as you have enough diamonds the command will also do an automatic conversion to diamond blocks†

/Diamond Bank Pay {Player} {Amount}
This command requires that the player you wish to pay is online. If this is the case the bank will check if you have the funds.
Should you not have the funds both you and the payer you are paying will get a message stating that the transaction cannot be complete,
You will be told your balance in your message, but the other player will not be told your balance.
If the transaction is successful both the server and players will have a transaction record††.

***
### Diamond Bank Shop
This section covers all of the shopping-based commands and how to use them.
***
/DBEcon Shop {Sign Block Position} {Price} {Stock Chest Block Position}
For this command to work you need to hold what you wish to sell and make sure you hold the amount of that item you wish to sell as well.
Making sure that you enter the command correctly the sign will become waxed, as long as you have stock in the chest other players can purchase the items.
You can also use the same chest for multiple shops. All purchases are stored on the server side in case you are offline. To retrieve your funds, use the command below.

/Diamond Bank Merchant Process
This command processes all of your shop purchases and pays the diamonds into your account. Please note that the transaction references will be dated from the time of purchase and not the time of running this command as both the server and customer have already processed the payment.

***
†At this current time there is no way to disable the automatic conversion.

††The Transaction record is a .json file which is located in a subfolder of the game directory. *If you use a 3rd party launcher please see their information regarding minecraft game directory location. The subfolder is called Diamond Bank. **On Servers the folder is Diamond Bank Server
