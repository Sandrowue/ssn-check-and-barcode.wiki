![image](https://github.com/user-attachments/assets/571324f5-3a97-44d9-91da-6a112a969525)

**PyQt6 korvattiin Pyside6 kanssa**

# PySide6-sovellus
Qt-yhtiö julkaisee Python-pohjaisten Qt-sovellusten luontia varten PySide-kirjastoa. Sen avulla alunperin C++ ympäristöön tarkoitetut käyttöliittymäkomponentit saadaan toimimaan Python sovelluksessa. Käyttöliittymä voidaan luoda puhtaasti koodaamalla tai siten, että käyttöliittymä piiretään QtDesingner tai QtCreator ohjelmien avulla. Ohjelmat tuottavat XML-pohjaisen käyttöliittymän kuvaustiedostoja. Micrososoftin vastine tähän on **XAML**, jota käsiteltiin WPF-sovellusten yhteydessä.

## Käyttöliittymätiedostot
Sovellus voi käyttää käyttöliitymätiedostoa käyttöliittymän piirtämiseen tai käyttöliittymätiedosto voidaan kääntää Python-koodiksi, jossa elementit ovat suoraan käytettävissä ja suurin osa IntelliSense-ohjeista on ohjelmoijan käytettävissä.

Seuraavassa esimerkissä on yksinkertainen käyttöliittymän `.ui`-kuvaustiedoston alku:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<ui version="4.0">
 <class>MainWindow</class>
 <widget class="QMainWindow" name="MainWindow">
  <property name="geometry">
   <rect>
    <x>0</x>
    <y>0</y>
    <width>800</width>
    <height>600</height>
   </rect>
  </property>
  <property name="windowTitle">
   <string>MainWindow</string>
  </property>
  <widget class="QWidget" name="centralwidget">
   <widget class="QPushButton" name="pushButton">
    <property name="geometry">
     <rect>
      <x>250</x>
      <y>140</y>
      <width>75</width>
      <height>23</height>
     </rect>
    </property>
    <property name="text">
     <string>PushButton</string>
    </property>
   </widget>
   <widget class="QLineEdit" name="lineEdit">
    <property name="geometry">
     <rect>
      <x>80</x>
      <y>140</y>
      <width>113</width>
      <height>20</height>
     </rect>
    </property>
   </widget>
```

Käyttöliittymä koostuu ikkunoista, joiden sisällä on ns. vipaimia (widget). Koodissa on määritelty sovelluksen pääikkuna (MainWindow) ja sen sisällä oleva tekstiruutu. QT:ssa niitä kutsutaan QLineEdit-elementeiksi. Elementille on annettu nimeksi `lineEdit`.

Käyttölittymätiedoston avulla voidaan luoda sovellus seuraavan koodin avulla:
```python
# MALLIPOHJA QT-SOVELLUKSEN RAKENTAMISEEN

# PYSIDE 6 MALLINEN SOVELLUKSEN PÄÄIKKUNA

# KIRJASTOJEN JA MODUULIEN LATAUKSET

# Järjestelmäkomentojen kirjasto
import sys # Tarvitaan sovelluksen argumenttien käsittelyyn
import os # Tarvitaan mm. hakemistopolkujen käsittelyyn

# Pyside kirjastot

from PySide6 import QtCore, QtGui, QtWidgets # Tärkeimmät Qt:n moduulit
from PySide6.QtUiTools import QUiLoader # Tarvitaan käyttöliitymätiedoston lataamiseen

#   luodaan käyttöliittymätiedoston lataajaobjekti QUiLoader-luokasta
loader = QUiLoader()

# Määritellään sovellusobjekti
app = QtWidgets.QApplication(sys.argv)

# Luodaan pääikkunan objekti ui-tiedoston perusteella, pääikkunalla ei ole isäntäobjekti
window = loader.load("mainWindow.ui", None)

# Asetetaan päåäikkunan nimi
window.setWindowTitle("TÄMÄ ON PÄÄIKKUNA")

label = window.findChild(QtWidgets.QLabel, "label")

# Muutetaan label elementin sisällön
label.setText('Muutettu tekstiä')

# Luodaan osoitin sovelluksen tilariville
statusBar = window.findChild(QtWidgets.QStatusBar, "statusbar")

# Kirjoitetaan teksti tilariville ja pidetään se näkyvissä koko ajan(-1)
statusBar.showMessage('Kaikki hyvin', -1)

# Määritllään ikkuna näkyväksi, oletuksena kaikki ikkunat ovat piilotettuja
window.show()

# Ajetaan sovellus, tämä luo tapahtumankäsittelijän (event loop)
# Python 2 sovelluksissa komento on app.exex_(), tuettu edelleen.
app.exec()
```
> :warning: Jos VisualStudioCodessa on koodin analysointi käytössä, esim. tietotyyppitarkistuksen takia, edellinen koodi merkitään virheelliseksi. Kun se on pois käytöstä, koodi toimii. Jos tarkistus halutaan pitää käytössä en tarkistettava, että osoitin palauttaa muun kuin tyhjän arvon. Seuraavassa koodikatkelmassa tarkistus on päällä: 

Asetus löytyy: `Extensions-Pylance-Manage Python > Analysis Type Checking Mode`

```python
# Luodaan osoite(pointer), joka viitta käyttöliittymän elementtiin label
label = window.findChild(QtWidgets.QLabel, "label")

# Tarkistetaan, että elementti on olemassa
if label != None:
    # Muutetaan label elementin sisällön
    label.setText('Muutettu tekstiä')
```

## Python-tiedostoksi käännetty käyttöliittymä
Joskus on helpompaa käsitellä käyttöliittymäelementtejä suoraan Python-objekeine. Käyttöliittymätiedosto konvertoidaan komennolla `pyside6-uic mainWindow.ui -o MainWindow.py`.

```python
# Form generated from reading UI file 'mainWindow.ui'
# ===================================================

# Tarvittavat kirjastot, automaatisesti lisättyt ei-käytetyt poistettu
from PySide6.QtCore import (QCoreApplication, QMetaObject, QRect)

from PySide6.QtWidgets import (QLabel, QLineEdit, QMenuBar, QPushButton, QStatusBar, QWidget)

# Luokko, josta luodaan varsinaisen ohjelman pääikkuna
class Ui_MainWindow(object):
    def setupUi(self, MainWindow):
        if not MainWindow.objectName():
            MainWindow.setObjectName(u"MainWindow")
        MainWindow.resize(800, 600)
        self.centralwidget = QWidget(MainWindow)
        self.centralwidget.setObjectName(u"centralwidget")
        self.pushButton = QPushButton(self.centralwidget)
        self.pushButton.setObjectName(u"pushButton")
        self.pushButton.setGeometry(QRect(250, 140, 75, 23))
        self.lineEdit = QLineEdit(self.centralwidget)
        self.lineEdit.setObjectName(u"lineEdit")
        self.lineEdit.setGeometry(QRect(80, 140, 113, 20))
        self.label = QLabel(self.centralwidget)
        self.label.setObjectName(u"label")
        self.label.setGeometry(QRect(80, 100, 47, 13))
        MainWindow.setCentralWidget(self.centralwidget)
        self.menubar = QMenuBar(MainWindow)
        self.menubar.setObjectName(u"menubar")
        self.menubar.setGeometry(QRect(0, 0, 800, 21))
        MainWindow.setMenuBar(self.menubar)
        self.statusbar = QStatusBar(MainWindow)
        self.statusbar.setObjectName(u"statusbar")
        MainWindow.setStatusBar(self.statusbar)

        self.retranslateUi(MainWindow)

        QMetaObject.connectSlotsByName(MainWindow)

    def retranslateUi(self, MainWindow):
        MainWindow.setWindowTitle(QCoreApplication.translate("MainWindow", u"MainWindow", None))
        self.pushButton.setText(QCoreApplication.translate("MainWindow", u"PushButton", None))
        self.label.setText(QCoreApplication.translate("MainWindow", u"TextLabel", None))
```

Koodissa määritellään elementtien tyypit ja nimet sekä niiden sijainti tulevassa ikkunaobjektissa. Esim. `self.pushButton.setGeometry(QRect(250, 140, 75, 23))` määrittelee painikkeen sijainnin: vasemman yläkulman koordinaatit ikkunassa ovat x: 250 px, y: 20 px, leveys: 75 px ja korkeus: 23 px. 
Määrtykset tallentuvat luokkaan, jossa on metodi `setupUi`, joka mahdollistaa elementiien käsitttelyn.
Varsinainen pääohjelma perii tämän luokan ja kutsuu `setupUi` metodia.

Varsinaisessa pääohjelmassa luodaan ikkunaolio. Sen tekemiseen tehdään uusi luokka, joka perii sekä `QMainWindow` että edellisen koodin `Ui_MainWindow` luokat. Tämän luokan konstruktori kutsuu sitten `setupUi` -metodia. Pääohjelma luo sovelluksen `QApplication`-luokasta. Ikkuna on muistettava tehdä näkyväksi, koska Qt:ssa ikkunat ovat oletuksena piilotettuja (hidden). Koodi päättyy tapahtumakäsittelijän (event loop / event handler) käynnistämiseen.

```python
# Käännetystä Käyttöliittymätiedostosta pääikkunan luominen

import os
import sys

from PySide6 import QtWidgets
from MainWindow import Ui_MainWindow

# Määritellään luokka joka perii QMainWindow- ja Ui_MainWindow
class MainWindow(QtWidgets.QMainWindow, Ui_MainWindow):
    def __init__(self):
        super().__init__()

        # Kutsutaa käyttöliittymän muodostusmetodia setupUI
        self.setupUi(self)

# Luodaan sovellus ja käynnistetään se
app = QtWidgets.QApplication(sys.argv)

# Luodaan objekti pääikkunalle ja tehdään siitä näkyvä
window = MainWindow()
window.show()

# Käynnistetään sovellus ja tapahtumakäsittelijä
app.exec()
```

Seuraavassa esimerkissä on kokonainen Pythoniksi käännetty käyttöliittymä, jossa on signal-slot-rakenne ja tyylimääritys sekä lisättyjä kommenteja:

```python
# -*- coding: utf-8 -*-

################################################################################
## Form generated from reading UI file 'hetu.ui'
##
## Created by: Qt User Interface Compiler version 6.8.0
##
## WARNING! All changes made in this file will be lost when recompiling UI file!
################################################################################

from PySide6.QtCore import (QCoreApplication, QDate, QDateTime, QLocale,
    QMetaObject, QObject, QPoint, QRect,
    QSize, QTime, QUrl, Qt)
from PySide6.QtGui import (QAction, QBrush, QColor, QConicalGradient,
    QCursor, QFont, QFontDatabase, QGradient,
    QIcon, QImage, QKeySequence, QLinearGradient,
    QPainter, QPalette, QPixmap, QRadialGradient,
    QTransform)
from PySide6.QtWidgets import (QApplication, QLabel, QLineEdit, QMainWindow,
    QMenu, QMenuBar, QPushButton, QSizePolicy,
    QSpinBox, QStatusBar, QWidget)

class Ui_MainWindow(object):
    
    # Luodaan pääikkkuna
    def setupUi(self, MainWindow):
        if not MainWindow.objectName():
            MainWindow.setObjectName(u"MainWindow")
        MainWindow.resize(1109, 960)
        MainWindow.setToolTipDuration(5000)

        # Määritellään käyttöliittymäelementit
        self.actionTallenna = QAction(MainWindow)
        self.actionTallenna.setObjectName(u"actionTallenna")
        self.actionLopeta = QAction(MainWindow)
        self.actionLopeta.setObjectName(u"actionLopeta")
        self.actionViivakoodi = QAction(MainWindow)
        self.actionViivakoodi.setObjectName(u"actionViivakoodi")
        self.actionNimilappu = QAction(MainWindow)
        self.actionNimilappu.setObjectName(u"actionNimilappu")
        self.actionTuosta = QAction(MainWindow)
        self.actionTuosta.setObjectName(u"actionTuosta")

        # Määritellään päävimpain, jonka sisälle muut vimpaimet sijoitetaan
        self.centralwidget = QWidget(MainWindow)
        self.centralwidget.setObjectName(u"centralwidget")
        self.ssnLineEdit = QLineEdit(self.centralwidget)

        self.ssnLineEdit.setObjectName(u"ssnLineEdit")
        self.ssnLineEdit.setGeometry(QRect(60, 60, 180, 35))

        # Tehdään oletusfontista poikkeavan fonttiasetus
        font = QFont()
        font.setPointSize(18)
        self.ssnLineEdit.setFont(font)
        self.label = QLabel(self.centralwidget)
        self.label.setObjectName(u"label")
        self.label.setGeometry(QRect(60, 30, 160, 30))

        # käytetään fonttiasetusta painikkeessa
        self.label.setFont(font)
        self.firstNameLineEdit_2 = QLineEdit(self.centralwidget)
        self.firstNameLineEdit_2.setObjectName(u"firstNameLineEdit_2")
        self.firstNameLineEdit_2.setGeometry(QRect(60, 130, 180, 35))
        self.firstNameLineEdit_2.setFont(font)
        self.LastNameLineEdit_2 = QLineEdit(self.centralwidget)
        self.LastNameLineEdit_2.setObjectName(u"LastNameLineEdit_2")
        self.LastNameLineEdit_2.setGeometry(QRect(280, 130, 180, 35))
        self.LastNameLineEdit_2.setFont(font)
        self.firstNameLabel = QLabel(self.centralwidget)
        self.firstNameLabel.setObjectName(u"firstNameLabel")
        self.firstNameLabel.setGeometry(QRect(60, 100, 160, 30))
        self.firstNameLabel.setFont(font)
        self.lastNameLabel = QLabel(self.centralwidget)
        self.lastNameLabel.setObjectName(u"lastNameLabel")
        self.lastNameLabel.setGeometry(QRect(280, 100, 160, 30))
        self.lastNameLabel.setFont(font)
        self.barcodeLabel = QLabel(self.centralwidget)
        self.barcodeLabel.setObjectName(u"barcodeLabel")
        self.barcodeLabel.setGeometry(QRect(60, 200, 300, 60))
        font1 = QFont()
        font1.setFamilies([u"Libre Barcode 128 Text"])
        font1.setPointSize(30)
        self.barcodeLabel.setFont(font1)
        self.printPushButton = QPushButton(self.centralwidget)
        self.printPushButton.setObjectName(u"printPushButton")
        self.printPushButton.setGeometry(QRect(280, 210, 100, 40))
        self.printPushButton.setFont(font)
        self.printPushButton.setStyleSheet(u"background-color: rgb(174, 156, 211);")
        self.printAmountspinBox = QSpinBox(self.centralwidget)
        self.printAmountspinBox.setObjectName(u"printAmountspinBox")
        self.printAmountspinBox.setGeometry(QRect(390, 210, 65, 40))
        self.printAmountspinBox.setFont(font)
        self.printAmountspinBox.setMaximum(999)

        # Asetetaan pääikkunan päävimpain
        MainWindow.setCentralWidget(self.centralwidget)

        # Määritellään valikko- ja tilarivit
        self.menubar = QMenuBar(MainWindow)
        self.menubar.setObjectName(u"menubar")

        # Luodaan valikkorivi
        self.menubar.setGeometry(QRect(0, 0, 1109, 21))
        self.menuEtusivu = QMenu(self.menubar)
        self.menuEtusivu.setObjectName(u"menuEtusivu")
        self.menuTulosta = QMenu(self.menuEtusivu)
        self.menuTulosta.setObjectName(u"menuTulosta")
        MainWindow.setMenuBar(self.menubar)

        # Luodaan tilarivi
        self.statusbar = QStatusBar(MainWindow)
        self.statusbar.setObjectName(u"statusbar")
        MainWindow.setStatusBar(self.statusbar)
        QWidget.setTabOrder(self.ssnLineEdit, self.firstNameLineEdit_2)
        QWidget.setTabOrder(self.firstNameLineEdit_2, self.LastNameLineEdit_2)
        QWidget.setTabOrder(self.LastNameLineEdit_2, self.printAmountspinBox)
        QWidget.setTabOrder(self.printAmountspinBox, self.printPushButton)

        self.menubar.addAction(self.menuEtusivu.menuAction())
        self.menuEtusivu.addAction(self.actionTallenna)
        self.menuEtusivu.addAction(self.menuTulosta.menuAction())
        self.menuEtusivu.addSeparator()
        self.menuEtusivu.addAction(self.actionLopeta)
        self.menuTulosta.addAction(self.actionViivakoodi)
        self.menuTulosta.addAction(self.actionNimilappu)

        # Kutsutaan metodia, joka muodostaa 8 bittiset elementtien nimet
        self.retranslateUi(MainWindow)

        # Määritellään signaali, joka annetaan kun tekstikenttää "lineEdit" muokataan
        self.ssnLineEdit.textChanged.connect(self.barcodeLabel.setText)

        QMetaObject.connectSlotsByName(MainWindow)
    # setupUi

    # Metodi elementtien nimien muutamiseksi Unicode -> 8 bit
    def retranslateUi(self, MainWindow):
        MainWindow.setWindowTitle(QCoreApplication.translate("MainWindow", u"MainWindow", None))
#if QT_CONFIG(tooltip)
        MainWindow.setToolTip(QCoreApplication.translate("MainWindow", u"Suomalainen Henkil\u00f6tunnus", None))
#endif // QT_CONFIG(tooltip)
        self.actionTallenna.setText(QCoreApplication.translate("MainWindow", u"Tallenna", None))
#if QT_CONFIG(shortcut)
        self.actionTallenna.setShortcut(QCoreApplication.translate("MainWindow", u"Ctrl+S", None))
#endif // QT_CONFIG(shortcut)
        self.actionLopeta.setText(QCoreApplication.translate("MainWindow", u"Lopeta", None))
        self.actionViivakoodi.setText(QCoreApplication.translate("MainWindow", u"Viivakoodi", None))
        self.actionNimilappu.setText(QCoreApplication.translate("MainWindow", u"Nimilappu", None))
        self.actionTuosta.setText(QCoreApplication.translate("MainWindow", u"Tuosta", None))
#if QT_CONFIG(tooltip)
        self.actionTuosta.setToolTip(QCoreApplication.translate("MainWindow", u"Tulosta Viivakoodi", None))
#endif // QT_CONFIG(tooltip)
#if QT_CONFIG(shortcut)
        self.actionTuosta.setShortcut(QCoreApplication.translate("MainWindow", u"Ctrl+Shift+B", None))
#endif // QT_CONFIG(shortcut)
        self.ssnLineEdit.setPlaceholderText(QCoreApplication.translate("MainWindow", u"ppkkvv-111A", None))
        self.label.setText(QCoreApplication.translate("MainWindow", u"Henkil\u00f6tunnus:", None))
        self.firstNameLabel.setText(QCoreApplication.translate("MainWindow", u"Etunimi:", None))
        self.lastNameLabel.setText(QCoreApplication.translate("MainWindow", u"Sukunimi:", None))
        self.barcodeLabel.setText(QCoreApplication.translate("MainWindow", u"Barcode 128", None))
        self.printPushButton.setText(QCoreApplication.translate("MainWindow", u"Tulosta", None))
        self.menuEtusivu.setTitle(QCoreApplication.translate("MainWindow", u"Tiedosto", None))
        self.menuTulosta.setTitle(QCoreApplication.translate("MainWindow", u"Tulosta", None))
    # retranslateUi
```

## Koodin suojaaminen ylikirjoittamiselta
Kun käytetään Python-koodiksi käännettyjä `.ui`-tiedostoja vaarana on se, että oma koodi tulee ylikirjoitetuksi aina kun käyttöliittymää päivitetään. VisualStudioCode - laajennus `Qt for Python` luo aina uuden python-käyttöliittymän, kun `.ui`-tiedosto tallennetaan QtDesignerissa (jos on tallennettu VisualStudioCoden projektin alle). Tästä syystä oma koodi ja automaattisesti luotu koodi kannattaa eriytttää. Seuraavassa esimerkissä sitä on tehty määrittelemällä pääikkunan luokalle ominaisuus `ui`, jonka sisällä on käännetyn käyttöliittymän elementit ja valmiit toiminnot:

```python
# Käännetystä Käyttöliittymätiedostosta pääikkunan luominen

import os
import sys

from PySide6 import QtWidgets
from MainWindow import Ui_MainWindow

# Määritellään luokka joka perii QMainWindow- ja Ui_MainWindow
class MainWindow(QtWidgets.QMainWindow, Ui_MainWindow):
    def __init__(self):
        super().__init__()

        # luodaan käyttöliittymä konvertoidun tiedoston perusteella MainWindown ui-ominaisuudeksi.
        # Tämä suojaa lopun MainWindow olion ylikirjoitukselta
        self.ui = Ui_MainWindow()

        # Kutsutaa käyttöliittymän muodostusmetodia setupUI
        self.ui.setupUi(self)

        # Kun Tulosta painiketta on klikattu, kutsutaan updatePrintedLabel-metodia# Itseohjelmoidut
        self.ui.tulostaPushButton.clicked.connect(self.updatePrintedLabel)

    # OHJELMOIDUT SLOTIT
    # Muutetaan tulostettuLabel:n sisältö: teksti ja väri
    def updatePrintedLabel(self):
        self.ui.tulostusStatusLabel.setText("Tulostettu")
        self.ui.tulostusStatusLabel.setStyleSheet(u"color: green")

# Luodaan sovellus ja käynnistetään se
app = QtWidgets.QApplication(sys.argv)

# Luodaan objekti pääikkunalle ja tehdään siitä näkyvä
window = MainWindow()
window.show()

# Käynnistetään sovellus ja tapahtumakäsittelijä
app.exec()
```

# Signlal slott rakenne
![Signal drawio](https://github.com/user-attachments/assets/e466da7b-ac86-407c-bb1c-fe3e5c6160d9)

