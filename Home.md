# This wiki will guide you through all of the features of the mod. Version 2.0.0+

Diamond Banking is an economy mod that elevates the long established usage of diamonds as a currency by providing a simple virtual accounting. We have created our mod with the intention of being a secure and traceable economy system, by tying your virtual balance to your game profile unique ID (referred to as UID from here onwards) which is by it's name unique and only you have this. This in turn means that only you and server admins can effectively access your diamonds.

---
## Server Side information

On the server there is a couple of things admins can do to settle any dispute between players, When recieving a report of a dispute by one or both parties the players should be told to send the transaction ID (referred to as TRN from here onwards) across with the report as this will speed up the process. It is encouragged but not required that they send their TRN .json file over to assist, however admins should NOT rely on the player sent files as they are human readable and can be tampered with to reflect their own interest. The server will have a folder called "Diamond Banking Server" and inside are TRN .json files that were generated during the transaction. Admins have the option of opening the file using a file browser (please consult your hosting providers information on how to open files) or they can use the admin command (this command requires OP privilege) **/DBECon Transaction "TRN"** this will directly read the associated file from the server and display the information as follows.<br>
Transaction ID: TRN<br>
Payee ID: UID<br>
Payor ID: UID<br>
Amount: *<br>
Timestamp: 01/01/1990 00:00:00<br>
Admins can then use this information to confirm the report and if it accurate, should the player/s send you their json file you can check the information to see if it matches.

---

## Client Side information

As a player you have several commands that you use to effectively use your virtual account and setup your own shops. Before we go into detail on the commands it is important to note that all transactions are logged and saved both on the server and on your client side, to view the transaction you open your minecraft folder and open the folder called "Diamond Banking" inside this folder are .json files with the prefix TRN- followed by your transaction ID (referred to as TRN from here onwards) these .json files are essential as they are the record of each transaction between you and another player or your shop and another player. Should you have a dispute with another player it is required that you provide the TRN to the server admins so they can view the transaction directly, You may also provide your .json file to the admin however they are informed to rely on the server saved file more than files submitted by players as the .json files can be altered.<br>
### The list of commands with descriptions
- **/Diamond Bank Balance** This displays your virtual account balance.
- **/Diamond Bank Deposit** This will deposit the currently held stack into your account providing the item is Diamonds or Diamond Blocks
- **/Diamond Bank Withdraw {Amount} {Compact}** The Amount is the number of diamonds to withdraw, Compact is either true or false. When true if you specify 9 or more in the amount the added stacks are automatically compacted into blocks.
- **/Diamond Economy Pay {Player} {Amount}** The Player is the online player you are paying the Amount is the number of diamonds you are paying the player, Both you and the player receive messages if the transaction succeeds or fails.
- **/Diamond Economy Shop {Sign Block Position} {Price} {Stock Chest Position}** The sign block position is used as the shop front and is what players will click on to buy the item. It is required that you specify the item and price on the sign before using this command as the sign becomes waxed once this command is used. The Price is the number of diamonds to sell for. The Stock chest position is the block position of the chest used for stock (MUST be in the same dimension) which means you could keep your stock chests at your base or farm and the sign could be in a common area (following individual server rules). When you run the command you need to hold the exact item you intend to sell for example if you were selling Ender Pearls for 2 Diamonds you need to hold Ender Pearls, **As Of V2.2.0 you can only sell full stacks due to the code design.**

- **/Diamond Economy Shop {Sign Block Position} {Price} {Stock Chest Position} {item}** Identical to the above command but instead of holding the item you choose it in the command at the {item} parameter

- **/Diamond Economy Process** This command is used to process all transactions from all of your shops,<br> - **Version 2.0.0: currently every transaction will send a message of the TRN which may be quite overwhelming on larger servers or servers with frequent purchases.** <br> - **Version 2.1.0+a: This version will give you a Ledger(written book) with every transaction inside to prevent message spam**

And that covers everything you need to know
## To view this wiki at anytime use the command /Diamond Banking Help to get a link