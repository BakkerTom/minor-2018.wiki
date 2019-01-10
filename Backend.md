Voor de back-end technologie heb ik gekozen voor Ruby on Rails. Ondertussen heb ik twee jaar ervaring met deze technologie, zowel bij mijn werk als bij mijn persoonlijke projecten. Aangezien de focus van de minor ligt bij het ontwikkelen van mobiele applicaties heb ik gekozen voor een voor mij vertrouwde techniek in het backend. Hierdoor was ik in staat in zeer korte tijd een uitgebreide webapplicatie te ontwikkelen.

De eerste stap was het verkrijgen van de attractie data. De meest omvangrijkende bron van attractie data is de ‘Rollercoaster Database’ ofwel RCDB. Deze database bestaat sinds 1996 en bevat alle achtbanen over de hele wereld. Dit bleek in mijn onderzoek ook de enige databron voor deze informatie te zijn, waar andere soortgelijke apps (zoals Coaster Counter) ook gebruik van maakte. RCDB is helaas een wat verouderde website, en stelt ook geen publieke API beschikbaar. Ik moest dus opzoek naar een manier om deze data zonder directe toegang te gebruiken in mijn app.

Over het algemeen veranderd de data in RCDB niet regelmatig. Op het moment zijn er nog geen 10.000 achtbanen in de database te vinden, en het aantal coaster dat jaarlijks wereldwijd wordt gebouwd is ook minimaal. Een kopie van de data maken door te crawlen is dus een prima optie. 10.000 records in een database moet zelfs een goedkope server nog kunnen dragen.

```ruby
class ParksCrawlerJob < ApplicationJob
  BASE_URL = 'https://rcdb.com/r.htm?ot=3'

  def perform(page_count)
    (1..page_count).each do |page_number|
      page = HTTParty.get "#{BASE_URL}&page=#{page_number}"
      parsed_page = Nokogiri::HTML page

      parsed_page.css('tbody tr').each do |table_row|
        table_cells = table_row.css 'td'
        name = table_cells[1].text
        rcdb_url = table_cells[1].css('a')[0]['href']
        location = table_cells[2].text
        status = table_cells[3].text

        Park.create name: name, location: location, rcdb_url: rcdb_url, status: status
      end
    end
  end
end
```
Ik heb in Ruby een crawler geschreven voor attractieparken en achtbanen. Ik kwam erachter dat wanneer je bij de zoekfunctie van RCDB geen zoekterm invult, je alle resultaten terugkrijgt. De zoekresultaten worden weergegeven in een standaard html tabel, wat het zeer eenvoudig maakte om de juiste te data te extracten. De resultaten werden gepagineerd maar hier was vrij eenvoudig overheen te loopen doormiddel van een query parameter in de url.



