Ik wilde mezelf uitdagen bij het ontwikkelen van de iOS applicatie. De app moest voor mij een bepaalde standaard aan kwaliteit hebben. Dit hield voornamelijk in dat de UI goed ontworpen en een gevoel van delight moest opwekken. Daarnaast wilde ik mezelf technisch uitdagen door zo min mogelijk third party libraries te gebruiken.

De eerste stap was het ontwikkelen van de basic flow. Eerst heb ik een app gemaakt waarmee je de logs handmatig kon invoeren. De logs werden opgeslagen d.m.v. Core Data. Daarna heb ik een zoek functionaliteit ontwikkeld.

# Loggen in de eerste versie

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

[Hier](https://github.com/BakkerTom/Parkhop/commit/259ace1c72be40f405f08eadcbb5c955229461e0#diff-1ecd2666dbb16680d9702d65592f5ef0) laat ik zien hoe ik met Core Data heb gewerkt. Ik gebruik het om de logs lokaal op de iPhone op te slaan. Het idee was dat ik in de toekomst deze data ook zou synchroniseren met iCloud, zodat de gebruiker toch de ervaring heeft van een gesynchroniseerd systeem, zonder dat ik daarvoor zelf de architectuur hoef te ontwikkelen.

# Zoekfunctionaliteit

Voor de zoekfunctionaliteit gebruik ik een `UITableView` samen met een `UISearchController`. De implementatie hier van was vrij straightforward. Om te voorkomen dat bij iedere keystroke een nieuwe search request naar mijn backend heb gedaan, throttle ik de requests.

```swift
extension DiscoverViewController: UISearchResultsUpdating {
    func updateSearchResults(for searchController: UISearchController) {
        guard (searchController.searchBar.text?.count)! > 0 else { return }

        self.searchTask?.cancel()

        let task = DispatchWorkItem { [weak self] in
            print("Fired Search")
            self?.filterContentForSearchText(searchController.searchBar.text!)
        }

        self.searchTask = task

        DispatchQueue.main.asyncAfter(deadline: DispatchTime.now() + 0.5, execute: task)
    }
}
```

Ik heb hiervoor gebruik gemaakt van de `DispatchQueue` en een `DispatchWorkItem`. Hierdoor kan ik de taak cancelen en schedulen in de toekomst.

# Add ride view

Voor het toevoegen van de rides had ik een modal UI ontworpen. Deze was vrij eenvoudig te implementeren als een storyboard view met een `present modally` segue. De standaard animatie is alleen niet wat ik wil. Daarom heb ik een custom transition geimplementeerd.

```swift
class ModalAnimator: NSObject, UIViewControllerAnimatedTransitioning {
    var presenting = true
    var originFrame = CGRect.zero

    private var duration: Double {
        return presenting ? 0.7 : 0.5
    }


    private var toTransFormation: CGAffineTransform {
        return presenting ? .identity : CGAffineTransform(translationX: 0, y: 500)
    }

    private var fromOpacity: CGFloat {
        return presenting ? 0.0 : 1.0
    }

    private var toOpacity: CGFloat {
        return presenting ? 1.0 : 0.0
    }

    func transitionDuration(using transitionContext: UIViewControllerContextTransitioning?) -> TimeInterval {
        return duration
    }

    func animateTransition(using transitionContext: UIViewControllerContextTransitioning) {
        let containerView = transitionContext.containerView
        let modalView = presenting ? transitionContext.viewController(forKey: .to) as! NewRideModalViewController : transitionContext.viewController(forKey: .from) as! NewRideModalViewController

        containerView.addSubview(modalView.view)
        modalView.backgroundView.alpha = fromOpacity
        modalView.modalView.transform = presenting ? CGAffineTransform(translationX: 0, y: 500) : modalView.modalView.transform

        UIView.animate(withDuration: duration, delay: 0.0, usingSpringWithDamping: 0.8, initialSpringVelocity: 0.3, options: .curveEaseInOut, animations: {
            modalView.backgroundView.alpha = self.toOpacity
            modalView.modalView.transform = self.toTransFormation
        }) { _ in
            transitionContext.completeTransition(true)
        }
    }

}

extension ModalAnimator: UIViewControllerTransitioningDelegate {
    func animationController(forPresented presented: UIViewController, presenting: UIViewController, source: UIViewController) -> UIViewControllerAnimatedTransitioning? {
        self.presenting = true
        return self
    }

    func animationController(forDismissed dismissed: UIViewController) -> UIViewControllerAnimatedTransitioning? {
        self.presenting = false
        return self
    }
}
```

Ik wilde de card interface ook kunnen dismissen met een gesture. In eerste instantie zou je denken dat je daar voor een `UIGestureRecognizer` zou gebruiken. Maar helaas werkte dit niet als ik zou willen, aangezien ik dan niet de mogelijkheid had om de kaart te bewegen met een gesture. Daarom heb ik een `UIPanGestureRecognizer` gebruikt.

```swift
 @IBAction func panHandler(_ sender: UIPanGestureRecognizer) {
        guard let view = sender.view else { return }

        let translation = sender.translation(in: view)

        switch sender.state {
        case .changed:
            let offset = translation.y < 0 ? -pow(-translation.y, 0.8) : translation.y
            view.transform = CGAffineTransform(translationX: 0, y: offset)
        case .ended:
            let velocity = sender.velocity(in: view)
            print(translation.y)
            if velocity.y >= 1500 || translation.y >= 150 {
                performSegue(withIdentifier: "unwindToDiscoveryView", sender: self)
            } else {
                UIView.animate(withDuration: 0.3, delay: 0.0, usingSpringWithDamping: 0.8, initialSpringVelocity: 0.3, options: .curveEaseInOut, animations: {
                    view.transform = .identity
                })
            }
        default:
            break
        }
    }
```

# Logging versie 2

Ik heb de app getest in Europapark. Uit deze test bleek dat het overzicht van de journal die ik had ontworpen eigenlijk niet zo interessant was. Daarom heb ik besloten om een andere UI te implementeren die meer was geinspireerd op apps als polar steps. De invalshoek hier was dus meer richten op trips.

Op dit punt heb ik ook de beslissing gemaakt om Core Data te laten varen en alle data in mijn backend service op te slaan. In het backend wordt de data opgedeeld in trips.

Voor de layout van de trips heb ik een `UICollectionView` gebruikt. Ik heb een pattern gebruikt voor het dequeen van cells, gekoppeld aan het model. Ik vond zelf dat dit de code een stuk duidelijker maakt.

```swift
// JournalViewController.swift
func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
    let trip = trips[indexPath.row]
    return trip.cellFor(collectionView, at: indexPath)
}

...

// Trip.swift
struct Trip: Codable {

    ...

    func cellFor(_ collectionView: UICollectionView, at indexPath: IndexPath) ->  UICollectionViewCell {
        let cell = collectionView.dequeueReusableCell(withReuseIdentifier: self.reuseIdentifier, for: indexPath) as! TripCollectionViewCell
        cell.setup(self)
        return cell
    }
}
```

# Location services
Een van de functies die ik graag wilde implementeren was suggesties gebaseerd op locatie. Het doel was dat de gebruiker een notificatie kreeg wanneer hij/zij in de buurt was van een attractie. Ik ben begonnen met een [ontwerp](https://sketch.cloud/s/mEqnJ/nRxnYqd) in Sketch.

Om de notificatiebar te tonen gebruik ik een `Container View` waarmee ik een View Controller kan embedden binnen een andere View Controller. In de segue zet ik een [reference](https://github.com/BakkerTom/Parkhop/blob/699e87978adbef19d61e454bd52022a35673b27e/Parkhop/Controllers/JournalViewController.swift#L52) naar de `containerview` in de [`NearbyBarViewController`](https://github.com/BakkerTom/Parkhop/blob/master/Parkhop/Controllers/NearbyBarViewController.swift). Hierdoor is de `NearbyBarViewController` verantwoordelijk voor het tonen van zichzelf. Zo blijft de logica encapsulated binnen deze controller.

In de [`NearbyBarViewController`](https://github.com/BakkerTom/Parkhop/blob/master/Parkhop/Controllers/NearbyBarViewController.swift) heb ik een `CLLocationManger` en start ik location updates op een nauwkeurigheid van 10m. Omdat ik de server niet wilde overbelasten met teveel requests, maak ik enkel requests wanneer de gebruiker 50m verplaatst.

```swift
guard Double((locationManager.location?.distance(from: lastLocation!))!) > 50.0 else {
    print("location change < 50m")
    if self.ride == nil { performApiCall(locValue: locValue) }
    return
}
```


