# Getting Help

After saving out the CSV file from Quicken, open a Terminal window on your MacBook and run the following command to list out the directory where it landed:

```
Kathys-MBP:savings_account kathyowen$ ls -lt data/private/
total 504
-rw-r--r--@ 1 kathyowen  staff    400 Sep 28 12:23 _Kathy's Finances-export-2019-09-28.csv_
-rw-r--r--  1 kathyowen  wheel  17474 Sep 19 19:39 spending2019.csv
-rw-r--r--@ 1 kathyowen  staff    483 Sep 19 19:18 export-2019-09-19.csv
-rw-r--r--  1 kathyowen  staff   7353 Sep 19 06:54 export-2019-09-03.csv
-rw-r--r--@ 1 kathyowen  staff   9982 Sep 15 09:10 spending2018.csv
...
-rw-r--r--  1 kathyowen  staff    654 Aug 19 17:55 cc-demo.csv
Kathys-MBP:savings_account kathyowen$ 
```

Check out the help with **savings.py -h**:

```
Kathys-MBP:savings_account kathyowen$ ./savings.py -h
usage: savings.py [-h] [--name NAME] [--savings SAVINGS]
                  [--quicken [QUICKEN [QUICKEN ...]]] [--outfile OUTFILE]
                  [--edit]

optional arguments:
  -h, --help            show this help message and exit
  --name NAME, -n NAME  Name for the Savings account
  --savings SAVINGS, -s SAVINGS
                        Path to the current spreadsheed for the Savings
                        account
  --quicken [QUICKEN [QUICKEN ...]], -q [QUICKEN [QUICKEN ...]]
                        Path(s) to Quicken transaction files
  --outfile OUTFILE, -o OUTFILE
                        Path for the CSV output
  --edit, -e            Edit the buckets at the end - trade between them
Kathys-MBP:savings_account kathyowen$ 
```

# Running the Command

Run **savings.py** with the following options:
* **-s _current-csv_**: give the path to the current CSV file that you saved out last time.
* **-q _output-file-from-quicken_**: give the path to the CSV file you just saved out from Quicken.
* **-e**:  tell the program to let you edit the money distribution at the end.

For example:

```     
Kathys-MBP:savings_account kathyowen$ ./savings.py -s data/private/spending2019.csv -q data/private/Kathy\'s\ Finances-export-2019-09-28.csv  -e
On 2019-09-26 00:00:00, '0.46' transferred from '' to 'Interest Earned'


Buckets:
  1. Home Maintenance         0.00  
  2. Home Improvement         0.00  
  3. Oil                      0.00  
  4. AAA                      0.00  
  5. Pool Care                0.00  
  6. Lawn Care                0.00  
  7. Vacation                 0.00  
  8. Party                    0.00  
  9. Babysitter               0.00  
 10. Kid Activities           0.00  
 11. Magazines                0.00  
 12. Car Insurance            0.00  
 13. Car Maintenance          0.00  
 14. Car Savings              0.00  
 15. Clothes                  0.00  
 16. Gifts                    0.00  
 17. Dan Swan's Taxes         0.00  
 18. Dan Life Insurance       0.00  
 19. Grammy                   0.00  
 20. Kathy Hair               0.00  
 21. Kathy Life Insurance     0.00  
 22. Water                    0.00  
 23. Taxes                    0.00  
 24. Charity                  0.00  
 25. Slush                    0.00   (default)

Total:  0.00

Remaining: 0.46


Enter the bucket and amount, 'n' for next: 
```

## Dividing Transfers into Buckets

It's asking for a bucket number, followed by some of the money from the transaction, in this format:

> _bucket-num_ _amount_

To put 20 cents toward "gifts," you enter:
```
16 0.20
```

To put 25 cents toward "oil," you enter:
```
3 0.25
```

Use **a** for all, to put the whole deposit into the chosen bucket.  To put it all in "Car Savings," you enter:
```
14 a
```

In this example, we put it all into "Home Improvement:"

```
Enter the bucket and amount, 'n' for next: 2 a

Final:


Buckets:
  1. Home Maintenance         0.00  
  2. Home Improvement         0.46  
  3. Oil                      0.00  
  4. AAA                      0.00  
  5. Pool Care                0.00  
  6. Lawn Care                0.00  
  7. Vacation                 0.00  
  8. Party                    0.00  
  9. Babysitter               0.00  
 10. Kid Activities           0.00  
 11. Magazines                0.00  
 12. Car Insurance            0.00  
 13. Car Maintenance          0.00  
 14. Car Savings              0.00  
 15. Clothes                  0.00  
 16. Gifts                    0.00  
 17. Dan Swan's Taxes         0.00  
 18. Dan Life Insurance       0.00  
 19. Grammy                   0.00  
 20. Kathy Hair               0.00  
 21. Kathy Life Insurance     0.00  
 22. Water                    0.00  
 23. Taxes                    0.00  
 24. Charity                  0.00  
 25. Slush                    0.00   (default)

Total:  0.46

Remaining: 0.00


My name is Lindsey.  Welcome to the vault.  How can I help you?
```

## Redistributing Between Your Buckets

The **-e** option put you into the "vault" after you are done with all the transactions.  From here, you can move money from bucket to bucket.

Your bank manager, a super-competent professional named "Lindsey," by default, shows how your money is currently divided, and prompts you to choose some money to move around.

For example:

```
My name is Lindsey.  Welcome to the vault.  How can I help you?


Buckets:

  1. Home Maintenance         2886.92
  2. Home Improvement         1461.96
  3. Oil                      3294.08
  4. AAA                      304.00
  5. Pool Care                942.87
  6. Lawn Care                564.00
  7. Vacation                 2789.50
  8. Party                    1119.00
  9. Babysitter               0.00  
 10. Kid Activities           0.00  
 11. Magazines                75.03 
 12. Car Insurance            0.00  
 13. Car Maintenance          1427.00
 14. Car Savings              4314.00
 15. Clothes                  1430.91
 16. Gifts                    3142.02
 17. Dan Swan's Taxes         146.63
 18. Dan Life Insurance       655.00
 19. Grammy                   0.00  
 20. Kathy Hair               22.50 
 21. Kathy Life Insurance     326.50
 22. Water                    1303.47
 23. Taxes                    5.00  
 24. Charity                  10.00 
 25. Slush                    0.00   (default)
 26. Cash Flow                0.00  

Total:  26220.39

Enter an amount, a source bucket and a destination bucket ('q' to quit): 
```

Enter the amount, the source bucket (where it comes from) and the destination bucket:

> _amount_ _source-bucket_ _destination-bucket_

To move $100 from "Home Maintenance" (bucket 1) to "Party" (bucket 8), you enter

```
100 1 8
```

To move $50 from "Clothes" (16) to "Home Improvement" (2), you enter:

```
50 16 2
```

The bank manager shows you all the buckets again, after the transfer, and allows you to make another.

Do this over and over, for as many imaginary transfers as you want, then enter **q** when you are done.

For example, this moves $200 from "Party" (bucket 8) and puts it toward "Home Improvement" (bucket 2), then immediately quits:

```
Enter an amount, a source bucket and a destination bucket ('q' to quit):  200 8 2


Buckets:

  1. Home Maintenance         2886.92
  2. Home Improvement         1661.96
  3. Oil                      3294.08
  4. AAA                      304.00
  5. Pool Care                942.87
  6. Lawn Care                564.00
  7. Vacation                 2789.50
  8. Party                    919.00
  9. Babysitter               0.00  
 10. Kid Activities           0.00  
 11. Magazines                75.03 
 12. Car Insurance            0.00  
 13. Car Maintenance          1427.00
 14. Car Savings              4314.00
 15. Clothes                  1430.91
 16. Gifts                    3142.02
 17. Dan Swan's Taxes         146.63
 18. Dan Life Insurance       655.00
 19. Grammy                   0.00  
 20. Kathy Hair               22.50 
 21. Kathy Life Insurance     326.50
 22. Water                    1303.47
 23. Taxes                    5.00  
 24. Charity                  10.00 
 25. Slush                    0.00   (default)
 26. Cash Flow                0.00  

Total:  26220.39

Enter an amount, a source bucket and a destination bucket ('q' to quit):  
```

You can do it again or exit.

## Leaving the Vault

Enter **q** to leave the vault.

The bank teller shows you the final distribution, and where the CSV output file is.

For example:

```
Enter an amount, a source bucket and a destination bucket ('q' to quit):  q

CSV is in /tmp/savings.csv

Name:  Savings

  1. Home Maintenance         2886.92
  2. Home Improvement         1661.96
  3. Oil                      3294.08
  4. AAA                      304.00
  5. Pool Care                942.87
  6. Lawn Care                564.00
  7. Vacation                 2789.50
  8. Party                    919.00
  9. Babysitter               0.00  
 10. Kid Activities           0.00  
 11. Magazines                75.03 
 12. Car Insurance            0.00  
 13. Car Maintenance          1427.00
 14. Car Savings              4314.00
 15. Clothes                  1430.91
 16. Gifts                    3142.02
 17. Dan Swan's Taxes         146.63
 18. Dan Life Insurance       655.00
 19. Grammy                   0.00  
 20. Kathy Hair               22.50 
 21. Kathy Life Insurance     326.50
 22. Water                    1303.47
 23. Taxes                    5.00  
 24. Charity                  10.00 
 25. Slush                    0.00   (default)
 26. Cash Flow                0.00  

Total:  26220.39
```

# Moving the CSV to Its New Home

The output CSV file will be the input for your next run of savings.py.  You will give savings.py the path to this file with the **-s** option shown above.

Check out the file and, if it is OK, move it out of the /tmp directory and into a safer one:

```
Kathys-MBP:savings_account kathyowen$ vi /tmp/savings.csv 
Kathys-MBP:savings_account kathyowen$ mv /tmp/savings.csv data/private/spending2019.csv 
Kathys-MBP:savings_account kathyowen$ 
```