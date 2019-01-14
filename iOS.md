Ik wilde mezelf uitdagen bij het ontwikkelen van de iOS applicatie. De app moest voor mij een bepaalde standaard aan kwaliteit hebben. Dit hield voornamelijk in dat de UI goed ontworpen en een gevoel van delight moest opwekken. Daarnaast wilde ik mezelf technisch uitdagen door zo min mogelijk third party libraries te gebruiken.

De eerste stap was het ontwikkelen van de basic flow. Eerst heb ik een app gemaakt waarmee je de logs handmatig kon invoeren. De logs werden opgeslagen d.m.v. Core Data. Daarna heb ik een zoek functionaliteit ontwikkeld. 

Alamofire is de standaard voor het maken van een netwerk request. Deze library abstraheert een hoop van de complexiteit van het maken van requests. Ik wilde kijken hoe je met de standaard netwerk library een request kon maken. Dit bleek vrij eenvoudig te zijn.

```swift
let urlString = "http://programmerenissexy.nl/api/rides"
        guard let url = URL(string: urlString) else { return }
        
        URLSession.shared.dataTask(with: url) { (data, response, error) in
            if error != nil {
                print(error!.localizedDescription)
            }
            
            guard let data = data else { return }
            
            do {
                let rides = try JSONDecoder().decode([Ride].self, from: data)
                
                DispatchQueue.main.async {
                    completion(rides)
                }
            } catch let jsonError {
                print(jsonError)
            }
        }.resume()
```