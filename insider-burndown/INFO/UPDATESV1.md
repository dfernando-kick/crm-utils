 I now want to heavily modify the tools/insider-burndown/index.html file.

  The email burn down does not work quite as I want it to.

  I want to separate the MTU and email send concerns. They
  should sit on different 'tabs'.

  The widgets at the top should remain where they are and be
  visible all the time. So the tabs should only effect the UI
  below these.

  ## Tab 1 - MTUs
  
  * Functionality the same as now.
  * This tab should show the burndown for each month
  * It should calculate the overage cost
  * The 'grain' is monthly
  * The "40M/mo Goal OR FIt Remaining Quota" option should still exist, so that I can manually adjust MTUs for each month
  * MTUs Used (Sum of Monthly Actuals) are not needed.



  ## Tab 2 - Emails

  This needs to work differently. The objective is to be able to forecast how many emails I can send per week, while safely burning down to the email cap, similar to a spreadsheet. It should let me go over the cap as well, and display an overage charge for this.

  * I should be able to enter the emails used to date.
  * It should break down by WEEK instead of MONTH.
  * It should take the difference between the annual cap (defaulted to 840M), and the emails used to date, and divide it amoung the remaining weeks.
  * I should be able to modify individual weeks manually
  * The "as of date" input should not be necessary - we are just forecasting the email distribution for the remaining weeks.
  * It should show me the projected emails for each month.


  ## Header widgets

  This section should remain. It should combine the costs for MTU and email overages as it currently does. The figures should be calculated from their respective tabs.

  ## Misc

  * The current week (Nov 29 - Dec 5) should be the first week.
  * The overage cost widget should have a toggle for AUD/USD.
  * Reverse the Remaining MTUS and Remaining Emails widgets so that the bar fills instead of drains.
  * Default contract reset date is 15/03/2027