# Help
### Arguments

* **-currentPrice** - displays current price of currency or gold
* **-priceOnDate** - displays price on selected date
* **-plot** - draws plot  
* **-min** -displays date when currency or gold have min price
* **-max** - displays date when currency or gold have max price
* **-sortCurrencies** - displays n currencies sorted towards difference between sell and buy price
* **-h** - displays help for application
### Additional arguments

* **-gold** - tag for gold
* **-c** - currency code
* **-nc** - N currencies
* **-d** - date
* **-s** - start date
* **-e** - end date

### Examples

* **-currentPrice -c EUR**
* **-currentPrice -c EUR -d 2020-02-15**
* **-priceOnDate -c EUR -s 2020-02-15 -e 2020-02-28**
* **-currentPrice - gold**
* **-currentPrice - gold -d 2020-02-15**
* **-plot -c EUR -s 2020-02-15 -e 2020-02-28**
![](https://github.com/konradplonka/NBPApp/blob/updates/img/plot2.PNG)
* **-plot -gold -s 2020-02-15 -e 2020-02-28**
![](https://github.com/konradplonka/NBPApp/blob/updates/img/plot1.PNG)
* **-min -c EUR -s 2020-02-15 -e 2020-02-28**
* **-max -c EUR -s 2020-02-15 -e 2020-02-28**
* **-min -gold -s 2020-02-15 -e 2020-02-28**
* **-max -gold -s 2020-02-15 -e 2020-02-28**
* **-sortCurrencies -nc EUR,USD,CHF,GBP,HUF -d 2020-01-20**