# Dokumentation

<nav>
  <ul>
    <li><a href="#section1">1. Funktionsumfang</a>
      <ul>
        <li><a href="#subsection1">1.1 Versand</a></li>
        <li><a href="#subsection2">1.2 Wunschzustellung</a></li>
      </ul>
    </li>
    <li><a href="#section2">2. Support</a></li>
    <li><a href="#section3">3. Installation</a> <ul>
        <li><a href="#subsection3">3.1 Dateien kopieren</a></li>
        <li><a href="#subsection4">3.2 Autoload hinzufügen</a></li>
        <li><a href="#subsection5">3.3 Modul aktivieren</a></li>
        <li><a href="#subsection6">3.4 Schreibrechte für die Logdatei</a></li>
        <li><a href="#subsection7">3.5 Eintragen des API-Schlüssels für Google Maps</a></li>
        <li><a href="#subsection8">3.6 Registrierung bei DHL</a></li>
        <li><a href="#subsection9">3.7 Gewählte Wunschzustellungservices in Bestätigungsmail anzeigen</a></li>
       </li>
    <li><a href="#section4">4. Konfiguration</a> <ul>
        <li><a href="#subsection10">4.1 Zugangsdaten</a></li>
        <li><a href="#subsection11">4.2 Internetmarke</a></li>
        <li><a href="#subsection12">4.3 Warenpost (auch international)</a></li>
        <li><a href="#subsection13">4.4 Versand</a></li>
        <li><a href="#subsection14">4.5 Retoure</a></li>
        <li><a href="#subsection15">4.6 Standortsuche</a></li>
        <li><a href="#subsection16">4.7 Wunschzustellung</a></li>
        <li><a href="#subsection17">4.8 Berechnung angezeigter Liefertage im Frontend</a></li>
        <li><a href="#subsection18">4.9 Verfahrens- und Teilnahmenummern</a></li>
        <li><a href="#subsection19">4.10 Separate Deaktivierbarkeit</a></li>
        <li><a href="#subsection20">4.11 Logging</a></li>
        <li><a href="#subsection21">4.12 E-Mails mit Informationen zu ausgewählten Wunschzustellung-Features</a></li>
        <li><a href="#subsection22">4.13 Ausschluss von Zahlungs- und Versandarten sowie Versandkostenregeln</a></li>
        <li><a href="#subsection23">4.14 Konfiguration von Verfahrens- und Teilnahmenummern im OXID Backend</a></li> 
        <li><a href="#subsection24">4.15 Postal Delivery Duty Paid</a></li>
        <li><a href="#subsection25">4.16 Economy</a></li>
        <li><a href="#subsection26">4.17 Closest Droppoint</a></li>
        <li><a href="#subsection27">4.18 Premium</a></li>
        <li><a href="#subsection28">4.19 Konfigurationsebenen für DHL Services</a></li>
       </li>
   <li><a href="#section5">5. Versandlabelerzeugung </a> <ul>
        <li><a href="#subsection29">5.1 Einzelnes Label erzeugen</a></li>
        <li><a href="#subsection30">5.2 Indivuduelles Versandlabel erstellen</a></li>
        <li><a href="#subsection31">5.3 Versandlabel in der DHL Spapelverabeitung</a></li>
        <li><a href="#subsection32">5.4  Automatische Versandlabelerstellung</a></li>
       </li>
   <li><a href="#section6">6. CSV-Export</a></li>
   <li><a href="#section7">7. Datenschutz-Grundverordnung (EU-DSGVO)</a> <ul>
  </ul>
</nav>



<h2 id="section1">1. Funktionsumfang</h2>

<p>Dieses Modul erm&ouml;glicht Ihnen eine Einbindung der DHL Produkte und Services f&uuml;r den Versand aus Deutschland und &Ouml;sterreich in Ihren Shop.</p>

<h3 id="subsection1">1.1 Versand </h3> 

<p>Die Versandservices umfassen aktuell die Erstellung von Versandlabels inklusive Filialrouting, Versandbest&auml;tigung, Beilegerretoure und die &Uuml;berpr&uuml;fung der Adresse auf Leitcodierbarkeit.</p>

<p>Labels k&ouml;nnen dabei einzeln, manuell im Batch oder automatisch &uuml;ber ein Consolenkommando erzeugt werden.<br />
&nbsp;</p>

<h3 id="subsection2">1.2 Wunschzustellung </h3> 

<p>Dieses Modul erm&ouml;glicht Ihren Kunden zus&auml;tzlich einen zeitlich unabh&auml;ngigen und &ouml;rtlich flexiblen Empfang von Paketen. Dabei integriert das Modul die Suche nach Packstationen und Filialen (in Deutschland) in Ihren Shop und erm&ouml;glicht Ihren Kunden Pakete wann und wo Sie m&ouml;chten zu empfangen.</p>

<p>Folgende Wunschzustellung-Services bietet das Modul:</p>

<ul>
	<li>Suche nach Filialen und Packstationen</li>
	<li>Angabe eines Liefertags</li>
	<li>Angabe eines Ablageorts oder Nachbars</li>
</ul>

![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/d22abf8f-b74f-4bee-8046-acedbbc991e7)
![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/f7ba71be-df8f-4437-911b-3949e0b3885a)
<p>&nbsp;</p>

<h2 id="section2">2. Support</h2>

<p>Der First-Level-Support wird von DHL und der Second-Level-Support von mediaopt &uuml;bernommen. Daher bitten wir Sie, Ihre <strong><u>Supportanfragen direkt an DHL zu richten.</u></strong> Nutzen Sie daf&uuml;r die folgende E-Mail-Adresse:
<a href="mailto:techsupport@dhl.de"> techsupport@dhl.de. </a>
</p>

<h2 id="section3">3. Installation</h2>

<p>Vor einer Neuinstallation sichern Sie bitte die Daten Ihres Shops. Sollten Sie ein Update vornehmen wollen und das Modul zuvor individuell angepasst haben, sichern Sie bitte Ihre &Auml;nderungen.&nbsp;<br />
Sollten Sie Bedenken bez&uuml;glich der Installation des Moduls haben, lassen Sie diese von fachkundigem Personal vornehmen; gerne unterst&uuml;tzen wir Sie dabei. Dieses Modul wurde f&uuml;r die OXID Shop Editionen CE, PE, EE unter den o.g. Versionen entwickelt. Folgen Sie der Anleitung f&uuml;r einen problemlosen Betrieb. Sollte es Unklarheiten in den Installationsanweisungen geben, freuen wir uns &uuml;ber Ihr Feedback (<a href="mailto:support@mediaopt.de">support@mediaopt.de</a>).</p>

<p>Bitte beachten Sie: damit das Modul problemlos funktioniert, muss es auf Ihrem PHP-Server <a href="https://www.php.net/manual/en/book.soap.php">die SOAP-Erweiterung</a> installiert werden.&nbsp;</p>

<h3 id="subsection3">3.1 Dateien kopieren</h3> 

<ul>
	<li>Stellen Sie eine Verbindung z.B. via FTP zu Ihrem Webserver her.</li>
	<li>Kopieren Sie den Inhalt des Verzeichnisses src/modules&nbsp;in das Stammverzeichnis ihres Shops.</li>
</ul>

<h3 id="subsection4">3.2 Autoload hinzufügen </h3> 

<p>Bitte f&uuml;gen Sie folgenden Eintrag in der composer.json Ihrer Oxid-Installation hinzu:</p>

<pre style="margin-left: 40px;">
&quot;autoload&quot;: {
    &quot;psr-4&quot;: {
      &quot;Mediaopt\\DHL\\&quot;: &quot;source/modules/mo/mo_dhl&quot;
    }
  }</pre>

<p>F&uuml;hren Sie danach im gleichen Ordner folgende&nbsp;Befehle aus:</p>

<pre style="margin-left: 40px;">
composer dump-autoload
</pre>

<pre style="margin-left: 40px;">
./vendor/bin/oe-console oe:module:install-configuration source/modules/mo/mo_dhl

./vendor/bin/oe-console oe:module:apply-configuration
</pre>

<p>Somit sehen Sie das Modul in der Liste der Erweiterungen.&nbsp;<br />
&nbsp;</p>

<p>F&uuml;r Oxid 6.2 und h&ouml;her m&uuml;ssen Sie den Ordner var/configuration beschreibbar machen (chmod 777).<br />
&nbsp;</p>

<p><em><strong>Wenn Sie das Modul updaten</strong></em>, m&uuml;ssen die Befehle:</p>

<pre style="margin-left: 40px;">
./vendor/bin/oe-console oe:module:install-configuration source/modules/mo/mo_dhl 

./vendor/bin/oe-console oe:module:apply-configuration</pre>

<p>abschlie&szlig;end nochmal ausgef&uuml;hrt werden, damit die neue Version auch &uuml;bernommen wird.</p>

<h3 id="subsection5">3.3 Modul aktivieren </h3> 

<p>Aktivieren Sie das Modul &uuml;ber die OXID Modulverwaltung <em>Erweiterung &gt; Module &gt; Post &amp; DHL&nbsp;Versand &gt; Stamm</em>.<br />
&nbsp;</p>

![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/ca064e3e-579d-4651-ba52-56619a654212)

<p>&nbsp;</p>

<h3 id="subsection6">3.4 Schreibrechte für die Logdatei</h3> 

<p>Zur Ablauf- und Fehlerdiagnostik protokolliert das Modul Ereignisse in Dateien mit dem Pr&auml;fix &quot;mo_dhl&quot; im Ordner &quot;/log&quot;. Stellen Sie daher bitte sicher, dass diese Dateien erstellt und bearbeitet werden k&ouml;nnen. Die Dateiberechtigungen k&ouml;nnen bspw. mit einem FTP-Client verwaltet werden.</p>

<h3 id="subsection7">3.5 Eintragen des API-Schl&uuml;ssels f&uuml;r Google Maps</h3>

<p>Siehe <a href="https://projects.mediaopt.de/projects/mopt-postp-ua/wiki#46-Standortsuche">Standortsuche</a><br />
<br />
Den erstellten und freigeschalteten Google API-Schl&uuml;ssel tragen Sie bitte ins&nbsp;Modul Einstellungen -&gt; Standortsuche -&gt; API-Schl&uuml;ssel.<br />
<br />
Den erstellten DHL Location API Key tragen Sie bitte ins Modul Einstellungen -&gt; Standortsuche -&gt;&nbsp;DHL Standortsuche Passwort.</p>

<p>&nbsp;</p>

<h3 id="subsection8">3.6 Registrierung bei DHL</h3>

<p>Um neben den Wunschzustellung Services auch die Versand-Services nutzen zu k&ouml;nnen, ist ein Zugang zum <a href="https://geschaeftskunden.dhl.de/">DHL Gesch&auml;ftskundenportal</a> erforderlich. Dar&uuml;ber hinaus m&uuml;ssen Sie f&uuml;r die Versandabwicklung &uuml;ber das Gesch&auml;ftskundenportal freigeschaltet sein - in diesem Fall ist der Men&uuml;punkt Versandabwicklung sichtbar. Bitte kontaktieren Sie f&uuml;r die Freischaltung Ihren DHL Kundenberater.</p>

![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/4b62293a-587d-4d6c-acce-296fe3336a33)


<h3 id="subsection9">3.7 Gew&auml;hlte Wunschzustellungservices in Best&auml;tigungsmail anzeigen</h3>

<p>In der E-Mail zur Bestellbest&auml;tigung werden die Wunschzustellung-Informationen standardm&auml;&szlig;ig entfernt.<br />
Die Informationen werden in die Smarty-Variablen moEmpfaengerservicesPreferredTime, moEmpfaengerservicesPreferredLocation, moEmpfaengerservicesPreferredNeighbour bzw. moEmpfaengerservicesPreferredDay geschrieben.<br />
Bei Bedarf k&ouml;nnen die Informationen hiermit in das gew&uuml;nschte E-Mailtemplate wieder eingebunden werden.</p>

<p>&nbsp;</p>

<h2 id="section4">4. Konfiguration</h2>

<p>Unter&nbsp;<em>Erweiterung &gt; Module &gt; Post &amp; Paket Versand &gt; Einstellungen </em>kann das Modul konfiguriert werden.</p>

<h3 id="subsection10">4.1&nbsp; Zugangsdaten:</strong></h3>

<p>Die Angabe der DHL Kundennummer (EKP) ist erforderlich, um das DHL-Wunschzustellung gem&auml;&szlig; den Gegebenheiten in Ihrer Region anbieten zu k&ouml;nnen.</p>

<p>Wenn Sie dar&uuml;ber hinaus auch die DHL-Versandservices nutzen wollen, m&uuml;ssen Sie auch Ihre Zugangsdaten f&uuml;r das Gesch&auml;ftskundenportal eintragen.</p>

<p><strong>Wichtig</strong>: Wenn Sie die Versand-Services testen m&ouml;chten, k&ouml;nnen Sie den Haken &quot;Nutze Testing-Webservice&quot; aktivieren, den Benutzernamen und Passwort leer lassen und als EKP &quot;3333333333&quot; eintragen - das gilt f&uuml;r die neue REST-API, mit der alten DHL API k&ouml;nnen Sie immer noch&nbsp;<br />
&quot;2222222222&quot; verwenden. Beachten Sie, dass mit der neuen API im Testmodus die Teilnahmenummer 02 eingetragen werden muss, wenn Sie alle DHL Services testen m&ouml;chten. F&uuml;r die einfachte Versandlabelerstellung ohne weitere Services k&ouml;nnen Sie auch weiterhin &quot;01&quot; benutzen.&nbsp;</p>

![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/30d0935c-3268-4e6b-a87c-f2f0a75a87e5)


<p>&nbsp;</p>

<h3 id="subsection11">4.2&nbsp;&nbsp;Internetmarke</strong></h3>

<p>F&uuml;r die Konfiguration seitens der deutschen Post, wenden Sie sich bitte an die Deutsche Post :&nbsp;<a href="https://www.deutschepost.de/de/i/internetmarke-porto-drucken/geschaeftskunden.html">https://www.deutschepost.de/de/i/internetmarke-porto-drucken/geschaeftskunden.html</a>&nbsp;</p>

<p>Vergessen Sie nicht, alle gew&uuml;nschten Optionen bei der deutschen Post zur Aktivierung anzufragen.&nbsp;</p>

<p>F&uuml;r die Benutzung der&nbsp;Internetmarke in Ihrem Shop&nbsp;brauchen Sie ein Konto bei der Portokasse:&nbsp;<a href="https://portokasse.deutschepost.de/portokasse/#!/">https://portokasse.deutschepost.de/portokasse/#!/</a></p>

<p>Tragen Sie Ihre Portokasse-Zugangsdaten ins entsprechende Feld in den Moduleinstellungen ein uns speichern Sie sie.&nbsp;<br />
<br />
Des Weiteren k&ouml;nnen Sie daf&uuml;r eine separate Versandart anlegen und sie unter dem Reiter DHL entsprechend konfigurieren.&nbsp;</p>

<p>&nbsp;</p>

<h3 id="subsection12"><strong>4.3&nbsp; Warenpost (auch International)</strong></h3>

<p>Seit dem Update auf die Version 1.6.0 l&auml;uft die Warenpost &uuml;ber DHL GKV,&nbsp; f&uuml;r die Einrichtung und Konfiguration wenden Sie sich bitte an <a href="https://projects.mediaopt.de/projects/mopt-postp-ua/wiki/Wiki/#36-Registrierung-bei-DHL">DHL</a>.</p>

<p>F&uuml;r die Benutzung der&nbsp;Warenpost in Ihrem Shop&nbsp;brauchen Sie ein Konto bei der Portokasse:&nbsp;<a href="https://portokasse.deutschepost.de/portokasse/#!/">https://portokasse.deutschepost.de/portokasse/#!/</a></p>

<p>Tragen Sie Ihre Portokasse-Zugangsdaten ins entsprechende Feld in den Moduleinstellungen ein uns speichern Sie sie.&nbsp;</p>

<p>Des Weiteren k&ouml;nnen Sie daf&uuml;r eine separate Versandart anlegen und sie unter dem&nbsp;Reiter DHL entsprechend konfigurieren.&nbsp;</p>

<p>&nbsp;</p>

<h3 id="subsection13"><strong>4.4&nbsp; Versand</strong></h3>

<p><strong>F&uuml;r die in Ihrem DHL Konto freigeschaltete Versandoptionen k&ouml;nnen Sie in Ihrem Oxid-Shop separate Versandarten anlegen und sie unter dem Reiter DHL entsprechend konfigurieren. Siehe auch 4.8, 4.13.&nbsp;</strong></p>

<p>Hier k&ouml;nnen Sie den Versand konfigurieren, inklusive der Gewichtsermittlung, der Absenderdaten und der genutzten Services.</p>

![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/5e80052e-3de8-4dd3-b6d7-d6eb955704b5)
![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/851a8a7e-7589-4798-ad9e-7f38ecfa3cb9)

![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/8fc9b519-94ed-4307-9bd7-52fc3e34c9a3)


<p>&nbsp;</p>

<p><strong>Nur leitcodierbare Adressen zulassen</strong>:</p>

<p>Aktivieren Sie die Checkbox, wenn Versandetiketten nur f&uuml;r Adressen erstellt werden sollen, die seitens DHL als leitcodierbar gelten. F&uuml;r nicht-leitcodierbare Adressen berechnet DHL in der Regel einen Aufschlag.</p>

<p><strong>Gewichtsermittlung:</strong><br />
&nbsp;</p>

<ul>
	<li>Standardgewicht - f&uuml;r einen Artikel (in kg): Das hier eingetragene&nbsp;Gewicht wird&nbsp;beim Erstellen der Versandetiketten verwendet, falls die automatische Gewichtsberechnung deaktiviert wird oder (bei aktivierter Gewichtsberechnung) f&uuml;r einen Artikel innerhalb der Bestellung kein Gewicht gepflegt ist.</li>
	<li>Paketgewicht automatisch berechnen: Ist dieses Feld aktiviert, werden die Paketgewichte automatisch auf Basis der Gewichte der enthaltenen Artikel sowie der prozentualen und fixen Gewichtsaufschläge berechnet.</li>
	<li>Prozentualer Gewichtsaufschlag für Füllmaterial: Prozentualer Gewichtsaufschlag f&uuml;r Verpackungsmaterial auf Basis der Summe der Artikelgewichte, wenn die automatische Gewichtsberechnung aktiviert ist.</li>
	<li>Gewichtsaufschlag für Verpackungsmaterial (in kg): Fester Gewichtsaufschlag in Kilogramm für Verpackungsmaterial, wenn die automatische Gewichtsberechnung aktiviert ist.<br />
	<br />
	Allgemeine Anforderungen: das Mindestgewicht eines Artikels darf nicht kleiner als 0.001 kg sein und das Mindestgewicht einer Sendung darf nicht kleiner als 0.01 kg sein.<br />
	<br />
	Das hei&szlig;t,&nbsp;solange das Shop-Gewicht eines Artikels und/oder das im Modul hinterlegte Standardgewicht kleiner als 0.001 ist, wird das Artikelgewicht auf 0.001 gesetzt. Ansonsten gilt eben das Gewicht des Artikels (solange es &gt;= 0.001&nbsp;und die automatische Berechnung aktiviert ist), oder das Standardgewicht (wenn das Artikelgewicht &lt;0.001 oder die automatische Berechnung deaktiviert ist.)&nbsp;</li>
</ul>

<p><strong>Absenderdaten: </strong></p>

<p>Tragen Sie hier die Adresse ein, die als Absender f&uuml;r die Versandlabelgenerierung genutzt werden soll</p>

<p><strong>Versand-Services:</strong></p>

<ul>
	<li>Filialrouting: Durch Aktivierung wird eine Sendung bei Unzustellbarkeit (z.B. Empf&auml;nger nicht ermittelbar) automatisch in die n&auml;chstgelegene Postfiliale weitergeleitet.</li>
	<li>Alternative E-Mail-Adresse f&uuml;r das Filialrouting (optional): Geben Sie hier Ihre E-Mail-Adresse an, wenn Sie als Versender die Abholinformation erhalten m&ouml;chten.</li>
	<li>Automatische Paketank&uuml;ndigungen aktivieren: Sollte die Kunden-E-Mail-Adresse an DHL &uuml;bermitteln werden, so wird Ihm von DHL eine Paketank&uuml;ndigung geschickt.</li>
	<li>Kunden-E-Mail-Adresse an DHL &uuml;bermitteln: Legen Sie fest, ob die E-Mail Adresse des Kunden an DHL &uuml;bermittelt werden soll. Bei der Option Auf Kundenwunsch &uuml;bermitteln erscheint, im Frontend bei jeder Versandart, der ein DHL-Produkt zugewiesen wurde, eine entsprechende Checkbox im Checkout-Prozess, sodass der Kunde &uuml;ber die Weitergabe seiner E-Mail-Adresse selbst entscheiden kann. Dies ist die empfohlene Einstellung gem&auml;&szlig; der DSGVO.</li>
	<li>GoGreen: GoGreen ist ein Service von DHL, bei dem die durch den Transport entstehenden Treibhausgase durch Klimaschutzprojekte ausgeglichen werden (Attraktiver Preis: 0,02 &euro; zzgl. MwSt. zus&auml;tzlich zum Paketpreis). Wird der Haken gesetzt, so wird im Frontend angezeigt, dass f&uuml;r den Versand mit DHL GoGreen verwendet wird. Bitte aktivieren Sie dieses Feld nur, wenn auch in den Einstellungen bei DHL f&uuml;r den Versand GoGreen aktiviert ist.</li>
</ul>

<h3 id="subsection14"><strong>4.5&nbsp; Retoure</strong></h3>

<p>Es gibt grunds&auml;tzlich zwei M&ouml;glichkeiten f&uuml;r die Retoure. Einerseits k&ouml;nnen Retourenbelege direkt der Lieferung beigelegt werden. Dies wird unter Beilegerretoure eingestellt. Dort kann auch eingestellt werden, welche Adresse als Empf&auml;nger der Beilegerretoure eingetragen werden soll.</p>

<p>Andererseits k&ouml;nnen auch im nachhinein Retourenlabels erzeugt werden. Der Empf&auml;nger wird hierbei im DHL Gesch&auml;ftskundenportal (https://www.dhl-geschaeftskundenportal.de) unter dem Men&uuml;punkt &quot;Retoure&quot; &gt; &quot;Einstellungen&quot; eingestellt.</p>

<p>Die jeweiligen receiverIds k&ouml;nnen dann L&auml;ndern im Oxid Adminbereich unter Shopeinstellungen &gt; L&auml;nder &gt; DHL zugewiesen werden.</p>

<p>Es kann auch eingestellt werden, dass f&uuml;r nicht stornierte, versendete Bestellungen ein &quot;Retourenlabel erstellen&quot;-Button in der Bestellhistorie des Kunden angezeigt wird. Hier kann unterschieden werden, ob der Button f&uuml;r alle Bestellungen angeboten wird oder nur f&uuml;r solche, welche mit DHL zugestellt wurden. Es kann zus&auml;tzlich eingestellt werden, wie lange Nutzer die M&ouml;glichkeit haben, Retouren zu erstellen.</p>

![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/dae11b1b-6562-43ae-8d78-e93f5d75b100)
![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/7adb4a37-516d-41d5-8149-88cae66abf7a)


<ul>
	<li>Beilegerretoure: Aktivieren Sie die Checkbox, wenn bei der Versandlabelgenerierung auch ein Beilegerretourelabel erzeugt werden soll</li>
	<li>Retoure-Empf&auml;ngerdaten: Hier k&ouml;nnen Sie entweder einstellen, dass die gleiche Adresse wie beim Versender f&uuml;r das Versandlabel genutzt werden kann oder aber eine alternative Adresse angeben.</li>
</ul>

<h3 id="subsection15"><strong>4.6&nbsp; Standortsuche</strong></h3>

<ul>
	<li>Maximale Trefferanzahl: Hier k&ouml;nnen Sie die maximale Anzahl an Treffern eines Suchergebnisses ausw&auml;hlen.</li>
	<li>Radius der Standortsuche: sorgt f&uuml;r mehr oder weniger Ergebnisse, wir empfehlen den Wert 5000 f&uuml;r optimale Standortsuche.&nbsp;</li>
	<li>API-Schl&uuml;ssel: Dieses Modul nutzt Google Maps um die Suchergebnisse darzustellen. Daher ist es erforderlich, einen API-Schl&uuml;ssel f&uuml;r Google Maps zu erzeugen und diesen unter dem Punkt &quot;Standortsuche&quot; einzutragen. Weitere Informationen zur Erzeugung eines solchen Schl&uuml;ssels finden Sie unter dem folgenden Link: <a href="https://developers.google.com/maps/documentation/javascript/get-api-key?hl=de#key">https://developers.google.com/maps/documentation/javascript/get-api-key?hl=de#key</a>
	<li>Sofern Sie Ihren Kunden den Direktversand an Postfilialen oder Paketshops anbieten m&ouml;chten, beachten Sie bitte folgenden Passus der Leistungsbeschreibung von DHL Paket (Anlage zum Gesch&auml;ftskundenvertrag): &bdquo;Der Absender stellt sicher, dass er berechtigt ist, der DHL die E-Mail-Adressen seiner Kunden zum Zwecke der Paketank&uuml;ndigung zu &uuml;bergeben.</li>
	<li><strong>Um DHL-Standorte sehen zu k&ouml;nnen</strong>, brauchen Sie jetzt auch eine <strong>DHL Location API</strong>:&nbsp;<a href="https://developer.dhl.com/api-reference/location-finder#get-started-section/overview">https://developer.dhl.com/api-reference/location-finder#get-started-section/overview</a>&nbsp;. Lassen Sie sich beim DHL Developer Portal registrieren und erstellen Sie dort eine App, der Sie die Location API zuweisen. Den API Key tragen Sie bitte ins Modul Einstellungen -&gt; Standortsuche -&gt;&nbsp;DHL Standortsuche Passwort.</li>
</ul>

<h3 id="subsection16"><strong>4.7&nbsp; Wunschzustellung</strong></h3>

<p>Hier k&ouml;nnen Angaben zu Uhrzeiten und Aufpreisen gemacht werden.</p>

<p>Damit das Modul eingesetzt werden kann, muss ein g&uuml;ltiger API-Schl&uuml;ssel f&uuml;r Google Maps vorliegen (vgl. Google Maps-Einstellungen).<br />
Zudem muss, da dieses Modul f&uuml;r Packstationen und Filialen vorgesehen ist, eine Lieferung nach Deutschland m&ouml;glich sein.</p>

<h3 id="subsection17">4.8 Berechnung angezeigter Liefertage im Frontend</h3>

<p>Der Liefertag liegt zum Zeitpunkt der physischen &Uuml;bergabe der Sendung an DHL mindestens zwei und maximal 6 Werktage in der Zukunft und darf kein Sonn- oder Feiertag sein.</p>

<p><strong>Cut-off time</strong><br />
Die Cut-off time bestimmt den Zeitpunkt, zu dem eine Sendung noch am selben Tag physisch bei DHL eingeliefert resp. von DHL abgeholt werden kann. Wurde die Cut-off time zum Zeitpunkt der Bestellung im Shop &uuml;berschritten, wird dieser Tag bei der Berechnung des ersten m&ouml;glichen Liefertages nicht ber&uuml;cksichtigt. Der fr&uuml;hstm&ouml;gliche angezeigte Liefertag im Frontend ist somit <u>vor</u> der Cut-off time der Bestelltag + zwei Werktage, <u>nach</u> der Cut-off time der Bestelltag + drei Werktage.</p>

<p><strong>Bearbeitungszeit</strong><br />
Wurde im Backend eine Bearbeitungszeit (preparation time for deliveries) zwischen einem und drei Werktagen eingestellt, verschiebt sich der Tag der physischen &Uuml;bergabe an DHL um die Anzahl der hier konfigurierten Werktage. Von diesem &Uuml;bergabetag ausgehend liegen die im Frontend angezeigten Werktage mindestens zwei und maximal 6 Werktage in der Zukunft. Die Voreinstellung der Bearbeitungszeit ist 0.</p>

![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/de50d1a5-5c9a-4fa1-940d-afd858cc8812)

<p><strong>Ausgeschlossene Tage zur physischen &Uuml;bergabe an DHL</strong><br />
Im Backend besteht die M&ouml;glichkeit, standardm&auml;&szlig;ig bestimmte Wochentage f&uuml;r die physische &Uuml;bergabe des Pakets an DHL auszuschlie&szlig;en, falls beispielsweise samstags nie eine Abholung oder Einlieferung stattfindet. An den optional auszuw&auml;hlenden Werktagen findet also (zus&auml;tzlich zu Sonn- und Feiertagen) keine &Uuml;bergabe von Paketen an DHL statt. Diese Angabe wird in die Berechnung der angezeigten Liefertage im Frontend einbezogen.</p>

<p><strong>Lieferzeit</strong><br />
Die zu den Artikeln in Shopware hinterlegte Lieferzeit findet keinen Eingang in die Berechnung des fr&uuml;hestm&ouml;glichen Liefertages. Besonders hohe Lieferzeiten k&ouml;nnen jedoch bewirken, dass die Liefertag-Option nicht angeboten werden kann.</p>

<p><strong>Werktage </strong><br />
Als Werktage gelten die Tage von Montag bis Samstag, Sonntage und bundesweite Feiertage werden bei der Bearbeitungszeit und der Berechnung m&ouml;glicher Liefertage &uuml;bersprungen.</p>

<p><strong>Frontend</strong><br />
Die Darstellung im Frontend beginnt mit dem ersten m&ouml;glichen Liefertag und umfasst die darauffolgenden vier Tage; Sonn- und Feiertage werden hier nicht angezeigt.</p>

<h3 id="subsection18"><strong>4.9&nbsp; Verfahrens- und Teilnahmenummern</strong></h3>

<p>Verfahren:&nbsp;dieses bezeichnet DHL Produkte, die f&uuml;r den Versand genutzt werden. N&auml;here Informationen zum Thema DHL Produkte finden Sie&nbsp;<a href="https://www.dhl.de/de/geschaeftskunden.html">hier.</a></p>

<p>Teilnahme-Nummer:&nbsp;diese erm&ouml;glicht die Untergliederung von Abrechnungen nach Standorten, Saisongesch&auml;ft oder unterschiedlichen Konditionen. Auch der umweltfreundliche Versand mit GoGreen wird als separate Teilnahme hinterlegt. Die Teilnahme ist 2-stellig numerisch von 00 bis 99 oder alphanumerisch von AA bis ZZ. Sie wird vom DHL Vertrieb vergeben. Zu jedem DHL Produkt (Verfahren) kann ein H&auml;ndler ein oder mehrere Teilnahmen verwenden. Es empfiehlt sich daher, dass die Anzahl der Teilnahmen bei der Konfiguration der Schnittstelle variabel zu halten. Siehe auch <a href="https://projects.mediaopt.de/projects/mopt-postp-ua/wiki/Wiki/#413-Konfiguration-von-Versand--und-Teilnahmenummern-im-OXID-Backend">Konfiguration von Versand- und Teilnahmenummern im OXID Backend</a>.</p>

<h3 id="subsection19"><strong>4.10&nbsp; Separate Deaktivierbarkeit</strong></h3>

<p>Alle Services lassen sich einzeln aktivieren resp. deaktivieren. So k&ouml;nnen Sie sicherstellen, dass bspw. sensible Bestellungen bei der Zustellung in die richtigen H&auml;nde gelangen oder gro&szlig;e Warensendungen nicht an Packstationen versendet werden.</p>

<p>Dabei unterscheidet sich die Zuordnung bestimmter Services. So werden beispielsweise Services&nbsp;Sperrgut und Alterssichtpr&uuml;fung direkt Artikeln und Kategorien zugewiesen. So ist es zum Beispiel m&ouml;glich einzelne Artikel oder allen Artikeln aus einer bestimmten Kategorie zuzuweisen, dass bei der Lieferung eine Alterssichtpr&uuml;fung auf 18 Jahre durchgef&uuml;hrt wird.</p>

<p>Der Service Nachnahme wird auf Zahlungsartebene zugewiesen, sodass die Zahlung direkt bei der Lieferung passiert. Bedenken Sie hier die Zusatzkosten.</p>

<p>Den Versandarten k&ouml;nnen die Services Ident-Check und Zusatzversicherung zugewiesen werden. So ist es beispielsweise m&ouml;glich Versandarten mit erh&ouml;hter Versicherung zu erstellen. Bedenken Sie auch hier die Zusatzkosten beim Versand.</p>

<p>N&auml;here Informationen zu den Services finden Sie auf der Seite des <a href="https://www.dhl.de/de/geschaeftskunden/paket/leistungen-und-services/services/service-loesungen.html">DHL Gesch&auml;ftskundenportals</a>.</p>

<h3 id="subsection20"><strong>4.11&nbsp; Logging</strong></h3>

<p>Jeder auftretende Fehler wird in Logdateien protokolliert (Loglevel: ERROR). Falls sie zus&auml;tzliche Informationen ben&ouml;tigen, k&ouml;nnen Sie das Loglevel INFO w&auml;hlen. F&uuml;r die Fehlerbehebung empfiehlt sich das Loglevel DEBUG anzuheben. Diese Logdateien k&ouml;nnen Sie selbstverst&auml;ndlich herunterladen indem Sie auf den Namen der Logdatei klicken.</p>

<h3 id="subsection21"><strong>4.12&nbsp; E-Mails mit Informationen zu ausgew&auml;hlten Wunschzustellung-Features</strong></h3>

<p>Standardm&auml;&szlig;ig werden die Informationen zu Liefertag,&nbsp;Ablageort und Nachbar in versendeten E-Mails nicht dargestellt. Sie k&ouml;nnen allerdings &uuml;ber die Variable <code>moEmpfaengerservicesPreferredTime</code>, <code>moEmpfaengerservicesPreferredLocation</code>, <code>moEmpfaengerservicesPreferredNeighbour</code> bzw. <code>moEmpfaengerservicesPreferredDay</code> in das entsprechende E-Mail-Template integriert werden.</p>

<h3 id="subsection22"><strong>4.13.&nbsp; Ausschluss von Zahlungs- und Versandarten sowie Versandkostenregeln</strong></h3>

<p>Das Modul gibt Ihnen die M&ouml;glichkeit bestimmte Zahlungs- und Versandarten sowie Versandkostenregeln vom DHL Versand auszuschlie&szlig;en. Dies k&ouml;nnen Sie im neuen DHL Reiter des jeweiligen Objektes tun.</p>

![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/c1b0fe9b-3569-4bb4-82e5-12c3ee1c609f)

<p>Dadurch k&ouml;nnen Sie verhindern, dass bestimmte Zahlsarten f&uuml;r Bestellungen &uuml;ber DHL verwendet werden oder aber Versandarten als nicht DHL-Versand markieren.</p>

<p>Da ein an eine Packstation oder Filiale adressiertes Paket nur von DHL zugestellt werden kann, kann man Versandarten ausschlie&szlig;en, falls die Lieferadresse eine Packstation oder Filiale ist. Dazu hakt man das jeweilige Kontrollk&auml;stchen ab. Analogerweise kann man auch Zahlarten ausschlie&szlig;en. Wir empfehlen, bei Verwendung des Wunschzustellung Optionen die Zahlarten &quot;Nachnahme&quot; und &quot;Vorauskasse&quot; zu deaktivieren, da &quot;Nachnahme&quot; mit Ablageort und Packstation nicht kompatibel und &quot;Vorauskasse&quot; nicht mit dem Liefertag kompatibel ist.</p>

<p>Hinweis: Versandkostenregeln k&ouml;nnen Produkte und Kategorien zugeordnet werden.<br />
Ohne eine manuelle Zuordnung von Produkten oder Kategorien, werden implizit alle Produkte und Kategorien einer Versandkostenregel zugeordnet.<br />
Um den Ausschluss von Versandarten f&uuml;r das DHL Modul sicherzustellen, sollte jeder Versandkostenregel, welche ausschlie&szlig;lich zum Versand via DHL geh&ouml;rt, mindestens ein Produkt oder eine Kategorie zugeordnet sein.</p>

<h3 id="subsection23"><strong>4.14&nbsp; Konfiguration von Verfahrens- und Teilnahmenummern im OXID Backend</strong></h3>

<p>Bei den Versandarten&nbsp;(unter dem Reiter DHL) haben Sie die M&ouml;glichkeit das zugeh&ouml;rige DHL-Produkt - Verfahrensnummer - (z.B. DHL Paket) auszuw&auml;hlen und die dazugeh&ouml;rige Teilnahmenummer.</p>

<p>Die Teilnahmenummern der verschiedenen DHL Produkte entsprechen jeweils den letzten zwei Stellen der zugeh&ouml;rigen Abrechnungsnummern. Sie finden Ihre Abrechnungsnummern im <a href="https://www.dhl-geschaeftskundenportal.de">DHL Gesch&auml;ftskundenportal</a> unter dem Men&uuml;punkt Vertragsdaten im Tab Vertragspositionen.</p>

<p><strong>Bitte beachten Sie:&nbsp;Der Service Premium kann ausschlie&szlig;lich bei Paket International angewendet werden.</strong></p>

![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/f8b783d8-a194-499e-8e23-b85473628b59)
![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/bd1bc3d2-356a-4b74-960b-a568beb09282)
![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/c5c6acbb-c477-4b84-8375-9490d8e18002)


<h3 id="subsection24"><strong>4.15&nbsp; Postal Delivery Duty Paid</strong></h3>

<p>DHL f&uuml;hrt mit&nbsp; Postal Delivered Duty Paid (Postal DDP) einen Service ein, der es erm&ouml;glicht, dass der Versender alle Einfuhrabgaben f&uuml;r den Empf&auml;nger bezahlt.&nbsp;Der Empf&auml;nger bezahlt nur im Bestellprozess und erh&auml;lt Ihr Paket ohne Bezahlvorgang und ohne Laufzeitverz&ouml;gerung bei der Zustellung - ganz einfach und kundenfreundlich. Der Postal DDP Service&nbsp;steht aktuell f&uuml;r folgende L&auml;nder zur Verf&uuml;gung (Stand Mai 2023):</p>

<ul>
	<li>Gro&szlig;britannien</li>
	<li>Norwegen</li>
</ul>

<p>Die Aufschaltung weiterer L&auml;nder ist bereits geplant.&nbsp;</p>

<p>Bitte beachten Sie: die Verantwortung f&uuml;r die Besorgung des l&auml;nderspezifischen Aufpreises tr&auml;gt ausschlie&szlig;lich der DHL-Kunde. Die Deutsche Post stellt&nbsp;keine Informationen &uuml;ber die voraussichtlichen Einfuhrabgaben zur Verf&uuml;gung. Es gibt aber verschiedene Anbieter die einen Duty &amp; Tax Calculator anbieten mit dem im Vorfeld die Abgaben berechnet werden k&ouml;nnen. Diese Abgaben k&ouml;nnen Sie dann ihren Kunden sofort bei Checkout in die Gesamtsumme miteinberechnen.&nbsp;</p>

<p>F&uuml;r mehr Informationen sehen Sie bitte:
<a href=https://github.com/mediaopt/dhl-oxid-hub/files/12028717/D_20220701_PDDP_Kundenprasentation_DE.pdf>D_20220701_PDDP_Kundenpräsentation_DE.pdf</a>
</p>

<p>So wird die Option im Oxid Backend konfiguriert:&nbsp;</p>

![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/39bc71a7-1369-4743-9594-fb74dedef26a)
![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/589e9beb-dab0-4c70-ad97-34477eab8749)


<p>Die Zolltarifnummer wird f&uuml;r das jeweilige Produkt auch im Oxid Backend eingetragen:&nbsp;</p>

![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/5b1ae7d9-efdf-4c85-8237-2131b2fad378)

<p>Das PDDP Schild wird auf dem Versandlabel gedruckt, und Zolltarifnummer wird in die CN23 Customs Declaration &uuml;bernommen.&nbsp;</p>

<h3 id="subsection25"><strong>4.16 Economy</strong></h3>

<p>Hier handelt es sich um DHL Standardzustellung.&nbsp;</p>

<h3 id="subsection26"><strong>4.17 Closest Droppoint</strong></h3>

<p>Ein Paket mit Service CDP wird an die n&auml;chstgelegene Abgabestellen des Empf&auml;ngers geliefert.&nbsp;DHL Paket bietet seinen Gesch&auml;ftskunden k&uuml;nftig die M&ouml;glichkeit, Paketsendungen ins EU-Ausland auf einfache Weise an Abgabestellen wie Paketautomaten oder Paketshops zu versenden. Dazu m&uuml;ssen sie lediglich die neue Zustellvariante &bdquo;Closest Droppoint&ldquo; ausw&auml;hlen. Die Angabe eines konkreten Abgabepunkts ist nicht erforderlich, das &uuml;bernimmt der jeweilige ausl&auml;ndische Zustellpartner der DHL im Zielland. Gesch&auml;ftliche Versender profitieren nicht nur von der leichten Beauftragung, sondern in der Regel auch von einem g&uuml;nstigeren Preis als bei der Haut&uuml;rzustellung und der Gewissheit, dass die Sendungen im ersten Zustellversuch ihr Ziel erreichen. Somit k&ouml;nnen Gesch&auml;ftskunden zuk&uuml;nftig sendungsindividuell zwischen einer &bdquo;Closest Droppoint&ldquo;-Zustellung und einer Haust&uuml;rzustellung ausw&auml;hlen.</p>

<p>Der CDP Service&nbsp;steht aktuell f&uuml;r folgende L&auml;nder zur Verf&uuml;gung (Stand Mai 2023):</p>

<ul>
	<li>D&auml;nemark</li>
	<li>Schweden</li>
	<li>Finnland</li>
	<li>&Ouml;sterreich</li>
	<li>Belgien</li>
</ul>

<p>Die Aufschaltung weiterer europ&auml;ischer L&auml;nder ist bereits geplant.</p>

![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/ea4c169e-adfa-4e88-9610-ffd4e41ab05e)

<h3 id="subsection27"><strong>4.18 Premium</strong></h3>

<p>Das DHL Paket International mit Service Premium wird bevorzugt und immer auf dem schnellsten Weg transportiert. Das Paket nimmt immer den n&auml;chstm&ouml;glichen Flug oder LKW in Richtung Zieldestination und wird auch im Zielland priorit&auml;r behandelt. So erreicht es deutlich schneller seinen Bestimmungsort. Diese Option ist nur f&uuml;r DHL Paket International verf&uuml;gbar.&nbsp;Innerhalb der EU kann dieser Service nicht abgew&auml;hlt werden - jede Sendung&nbsp;in ein EU-Zielland wird mit Service Premium geliefert.&nbsp;</p>

![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/ff498955-6ccc-4ac3-8f01-736056d3c0fd)

<h3 id="subsection28">4.19 Konfigurationsebenen f&uuml;r DHL Services</h3>

<p>Folgende DHL Services sind in den globalen Moduleinstellungen zu konfigurieren:&nbsp;</p>

<table border="1" cellpadding="1" cellspacing="1">
	<thead>
		<tr>
			<th scope="col">DHL Service</th>
			<th scope="col">Modulkonfiguration</th>
		</tr>
		<tr>
			<td>Filialrouting</td>
			<td>Versand - Services</td>
		</tr>
		<tr>
			<td>Automatische Paketank&uuml;ndigung&nbsp; &nbsp; &nbsp; &nbsp;&nbsp;&nbsp;</td>
			<td>Versand - Services</td>
		</tr>
		<tr>
			<td>GoGreen</td>
			<td>Versand - Services</td>
		</tr>
		<tr>
			<td>Beilegeretoure</td>
			<td>Beilegeretoure</td>
		</tr>
		<tr>
			<td>Zustellung am gew&auml;hlten Liefertag</td>
			<td>Wunschzustellung - Liefertag&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;</td>
		</tr>
		<tr>
			<td>Zustellung an Ablageort</td>
			<td>Wunschzustellung - Ablageort</td>
		</tr>
		<tr>
			<td>Zustellung an Nachbar</td>
			<td>Wunschzustellung - Nachbar&nbsp;</td>
		</tr>
		<tr>
			<td>Nachnahme</td>
			<td>Nachnahme - Kontodaten&nbsp;</td>
		</tr>
	</thead>
</table>

<p>Wo alle anderen DHL Services zu konfigurieren sind, k&ouml;nnen Sie der folgenden Tabelle entnehmen:&nbsp;</p>

<table border="1" cellpadding="1" cellspacing="1">
	<thead>
		<tr>
			<th scope="col">DHL Service</th>
			<th scope="col">Konfigurationsebene</th>
		</tr>
		<tr>
			<td>Ident-Check</td>
			<td>Versandart -&gt; DHL</td>
		</tr>
		<tr>
			<td>Transportversicherung</td>
			<td>Versandart -&gt; DHL</td>
		</tr>
		<tr>
			<td>PDDP, Economy, CDP, Premium</td>
			<td>Versandart -&gt; DHL</td>
		</tr>
		<tr>
			<td>Vorausverf&uuml;gung bei Unzustellbarkeit&nbsp; &nbsp;</td>
			<td>Versandart -&gt; DHL</td>
		</tr>
		<tr>
			<td>Age-Check</td>
			<td>Artikel -&gt; DHL&nbsp; / Kategorie&nbsp;-&gt; DHL&nbsp; &nbsp;&nbsp;</td>
		</tr>
		<tr>
			<td>Sperrgut</td>
			<td>Artikel -&gt; DHL&nbsp; / Kategorie -&gt; DHL</td>
		</tr>
		<tr>
			<td>Nachnahme</td>
			<td>Zahlungsart -&gt; DHL</td>
		</tr>
	</thead>
</table>

<h2 id="section5"><strong>5. Versandlabelerzeugung</strong></h2>

<p>Es stehen Ihnen verschiedene Optionen zur Verf&uuml;gung, um Versandlabel zu erzeugen.</p>

<h3 id="subsection29"><strong>5.1&nbsp; Einzelnes Label erzeugen</strong></h3>

<p>Wenn Sie das Versandlabel einer einzelnen Bestellung erstellen m&ouml;chten, k&ouml;nnen Sie dies direkt im DHL-Reiter der Bestellung tun. Dort werden Ihnen auch bereits erstellte Labels angezeigt.</p>

![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/d0227eed-3f1a-4442-8c76-80920bbb5207)

<h3 id="subsection30"><strong>5.2&nbsp; Indivuduelles Versandlabel erstellen</strong></h3>

<p>Im gleichen Tab haben Sie auch die M&ouml;glichkeit ein induviduelles Versandlabel erstellen. Dabei k&ouml;nnen Sie die Eingabewerte wie beispielsweise die Adresse oder das Paketgewicht vor dem Absenden bearbeiten.</p>

![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/b44ac88f-3b83-4449-9dda-cdc9182df715)

<h3 id="subsection31"><strong>5.3&nbsp; Versandlabel in der DHL Spapelverabeitung</strong></h3>

<p>Sollten Sie mehrere Versandlabel gleichzeitig erstellen lassen wollen, so k&ouml;nnen Sie diese unter DHL Stapelverarbeitung ausw&auml;hlen und dann f&uuml;r alle gew&auml;hlten Bestellungen Label erstellen lassen.</p>

![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/d2215d14-07a2-45ee-a170-4ca216aec539)

<h3 id="subsection32"><strong>5.4&nbsp; Automatische Versandlabelerstellung</strong></h3>

<p>Es gibt auch die M&ouml;glichkeit, Versandlabel automatisch erstellen zu lassen. Dies passiert &uuml;ber einen Kommandozeilenbefehl, den Sie auf Ihrem Server ausf&uuml;hren lassen m&uuml;ssen. Wir empfehlen, diesen Befehl &uuml;ber einen Cronjob regelm&auml;&szlig;ig ausf&uuml;hren zu lassen.</p>

<p>Bei dem Befehl stehen Ihnen zus&auml;tzliche Parameter zur Verf&uuml;gung, um nur bezahlte Bestellung zu ber&uuml;cksichtigen oder nur Bestellungen mit bestimmten Status.</p>

![image](https://github.com/mediaopt/dhl-oxid-hub/assets/138779501/bf610ad6-5a3f-4fe4-b002-43fac769afe2)

<h2 id="section6"><strong>6. CSV-Export</strong></h2>

<p>In der DHL Stapelverarbeitung gibt es die Option eines CSV-Export, in dem die ausgew&auml;hlten Bestellungen als CSV-Datei exportiert werden, die dann im Gesch&auml;ftskundenportal importiert werden kann.<br />
Die Sendungsdaten in der CSV-Datei enthalten, wenn m&ouml;glich, eine Abrechnungsnummer.<br />
Diese Abrechnungsnummer setzt sich aus der EKP, einer Verfahrens- und einer Teilnahmenummer zusammen.<br />
Die EKP wird global gesetzt; Verfahrens- und Teilnahmenummern werden mit Versandarten verkn&uuml;pft.<br />
Dies wird &uuml;ber &quot;Erweiterungen &gt; Module &gt; Post &amp; DHL Versand&nbsp;&gt; Einstell.&quot; konfiguriert.<br />
Wenn eine Bestellung abgeschlossen wird, wird die konfigurierte EKP sowie die mit der gew&auml;hlten Versandart verkn&uuml;pfte Verfahrens- bzw. Teilnahmenummer in die Bestellung &uuml;bernommen.<br />
Diese Informationen k&ouml;nnen nachtr&auml;glich &uuml;ber &quot;Bestellungen verwalten &gt; Bestellungen &gt; DHL&quot; ge&auml;ndert werden.<br />
Wenn einer Bestellung die Information &uuml;ber EKP, Verfahrens- oder Teilnahmenummer fehlen, wird diese erg&auml;nzt, sofern eine EKP konfiguriert bzw. eine Verfahrens- oder Teilnahmenummer mit der Versandart verkn&uuml;pft ist.</p>

<p>&nbsp;</p>

<h2 id="section7"><strong>7. Datenschutz-Grundverordnung (EU-DSGVO)</strong></h2>

<p>Im Rahmen der Erfassung der Lieferadresse speichert das Modul personenbezogene Daten zum Nachbarn oder Ablageort in einem Kommentarfeld an der jeweiligen Bestellung.<br />
Im Frontend wird vom Eingabefeld Nachbar zum Standard-Datenschutztext verlinkt, ggf. ist dort eine Erg&auml;nzung erforderlich.&nbsp;</p>

<p>&nbsp;</p>

