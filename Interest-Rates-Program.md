#--------------------------------------------- Code Deliverable 1:

See file uploads:

`Interest-Rates-w2.py`

![interest-rates-hw-w2-right](https://github.com/user-attachments/assets/6a8718bc-322a-462f-aeaa-6baac25eee4b)


#--------------------------------------------- Graph Deliverable:

![interest-rates-fixed](https://github.com/user-attachments/assets/0e2f1c7f-eb22-4246-ad84-29af4c54fca1)


#--------------------------------------------- Notes: 

Program initially returned the following graph: 

![interest-rates-graph](https://github.com/user-attachments/assets/16111c04-31e7-4025-b277-b841102abcd6)

Error was repaired in class, correct multigraph was returned. 

#--------------------------------------------- Submission: 

1) I totally skipped the copy paste part so I may have messed up but it's 3am rn so screw it
2) Figure has two subplots, one on other. Labels match assignment.
3) Colors are not default, I like the dark color scheme, and I went with Red and Teal with blackout style 'dark_background'
4) Linestyle is solid because everything else looked like hell on high DPI displays. 
5) X and Y axis are labelled on both graphs. They are also set to share axis to display scale. 
6) Subplots are labelled according to their bank number. 
7) I would personally use bank 2, as 3.6% compounding monthly will rapidly outgrow 3.875% compounded quarterly. 
8) Already had a suptitle onboard, check prior code. 

EQUATION IN USE:

`    bankX = the Amount of money in your account`

`    P = Principal, so the money you started with`

`    r= the annual interest rate as a decimal number`

`    n=the number of times the interest is compounded in a year (quarterly = 4, monthly = 12)`

`    t= time in decimal years`
    
`    bank1 = P*(1+Rate_1/n1)**(n1*time)`