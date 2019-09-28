You need to save out Quicken transactions to feed to the savings.py program.  Savings.py reads all of them and divides them into your buckets in savings.

These instructions were from my MacBook.

1. Launch Quicken.
2. In the navigation panel, go to My Savings (or some other account you want to divide up).
3. In the main panel, select the date range you want.
4. Click the Refresh icon in the top, to get all the latest data from the bank.
5. From the File menu at the top, pull down **Export > Register Transactions to CSV File...**.
   ![](https://github.com/kdowenfamily/Work-Owen/blob/master/wiki/quicken/Screen%20Shot%202019-09-14%20at%203.55.23%20PM.png)
   A little **Export Options** pop-up appears.
6. Select **All Visible Options**, check off **Include Scheduled Transactions**, and click **Next**.
   ![](https://github.com/kdowenfamily/Work-Owen/blob/master/wiki/quicken/Screen%20Shot%202019-09-14%20at%203.55.53%20PM.png)
   The pop-up changes to select the name and location of the CSV.
7. Select the CSV file's name and location, and click **Save**.
   ![](https://github.com/kdowenfamily/Work-Owen/blob/master/wiki/quicken/Screen%20Shot%202019-09-14%20at%203.56.14%20PM.png)
8. Find the CSV file with **Finder** and move it to ~/Work-Owen/pythonstuff/savings_account/data/private.
   ![](https://github.com/kdowenfamily/Work-Owen/blob/master/wiki/quicken/Screen%20Shot%202019-09-14%20at%203.59.16%20PM.png)