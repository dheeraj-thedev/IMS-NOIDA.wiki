Welcome to the IMS-NOIDA wiki!

``
import re
from robobrowser import RoboBrowser
from bs4 import BeautifulSoup as bs

def getData(from_station , to_station):
    br = RoboBrowser()
    br.open("http://www.delhimetrorail.com/metro-fares.aspx")
    form = br.get_form()
    form['ctl00$MainContent$ddlFrom'].value = from_station#"AIIMS"
    form['ctl00$MainContent$ddlTo'].value = to_station#"BADARPUR"
    br.submit_form(form)
    src = str(br.parsed())
    return src


if __name__ == '__main__':
    print( getData("AIIMS","BADARPUR"))



br = RoboBrowser()
br.open("http://www.delhimetrorail.com/metro-fares.aspx")
form = br.get_form()
form['ctl00$MainContent$ddlFrom'].value = "AIIMS"
form['ctl00$MainContent$ddlTo'].value = "BADARPUR"
br.submit_form(form)
src = str(br.parsed())

soup= bs(src,'html.parser')
divs=soup.find("div", class_="fare_new_nor_right")
for d in divs:
    print(d) #(Class="fare_new_nor_right"))
divs=soup.find("div", class_="fare_new_right_right")
for d in divs:
    print(d) #(Class="fare_new_nor_right"))

divs=str(soup.find("div",class_="fr_sect1"))
strtindex =str(divs).index('<ul>')
endindex=str(divs).index('</ul>')

#for d in range(strtindex,endindex):
print(divs[strtindex:endindex])

``