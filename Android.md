# Kotlin
Bij het ontwikkelen van de android applicatie heb ik gekozen om te programmeren in Kotlin. Het was al een tijd geleden dat ik Java had gebruikt, en omdat Kotlin veel weg heeft van Swift dacht ik dat dit een verstandige keuze was. Ook Google geeft aan dat Kotlin de toekomst van het programmeren voor Android is.

In de [`Ride`]() klasse maak ik gebruik van een companion object. Hierdoor krijg ik een interface voor het queryen van data die lijkt op ActiveRecord uit Rails

```kotlin
class Ride: Serializable {

    ...

    companion object {
        fun popular(callback: (result: ArrayList<Ride>) -> Unit) {
          ...
        }

        fun search(searchTerm: String, callback: (result: ArrayList<Ride>) -> Unit) {
          ...
        }
    }
}
```
Voorbeeld ([`SearchFragment`]())
```kotlin
Ride.search(searchTerm) { results -> adapter.updateData(results) }
```

Ook heb ik gebruik gemaakt van [extensions]().

# Bar bottom navigation / Fragments
In eerdere apps die ik heb ontwikkeld op Android maakte ik alleen maar gebruik van losstaande `Activities`. In deze applicatie heb ik maar één `Activity` en meerdere `Fragments`.

```kotlin
class MainActivity : AppCompatActivity() {


    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        supportActionBar?.title = "Journal"

        // Load the default fragment
        loadFragment(JournalFragment())
        navigation.setOnNavigationItemSelectedListener(mOnNavigationItemSelectedListener)

        val realm = Realm.getDefaultInstance()
        Log.i("Realm", realm.path)
    }

    private fun loadFragment(fragment: Fragment) {
        supportFragmentManager.beginTransaction().replace(R.id.frame_container, fragment).commit()
    }

    private val mOnNavigationItemSelectedListener = BottomNavigationView.OnNavigationItemSelectedListener { item ->
        when (item.itemId) {
            R.id.navigation_journal -> {
                supportActionBar?.title = "Journal"
                loadFragment(JournalFragment())
                return@OnNavigationItemSelectedListener true
            }
            R.id.navigation_discover -> {
                supportActionBar?.title = "Discover"
                loadFragment(SearchFragment())
                return@OnNavigationItemSelectedListener true
            }
            R.id.navigation_settings -> {
                supportActionBar?.title = "Settings"
                loadFragment(SettingsFragment())
                return@OnNavigationItemSelectedListener true
            }
        }
        return@OnNavigationItemSelectedListener false
    }

}
```

In de bovenstaande activity wordt getoond hoe de `BottomNavigationView` werkt. Ik ben zelf geen fan van deze techniek, aangezien het veel boilerplate code vereist voor het simpelweg switchen van een aantal views. Waarom kan het `Fragment` niet gedefinieerd worden in de `menu`-resource?

# Volley netwerk requests
In eerste instantie wilde ik, net als in mijn iOS applicatie, een native manier gebruiken voor data-requests. Na uitgebreid op het internet gezocht te hebben heb ik deze ambitie opgegeven. Vrijwel overal online wordt het gebruik van een library aangeraden. Dit was iets wat ik sowieso vaker tegenkwam. Zelfs standaard libraries worden via gradle binnengehaald. Dit is toch wel een opzienbaarlijk verschil met iOS, waar het managen van dependecies nog steeds iets lastigs blijft.

Voor netwerk requests heb ik de `volley` library van Google gebruikt. Voorbeelden hier van kun je zien in de [`Ride`]() class. Voor het laden van afbeeldingen maak ik gebruik van

# Realm database

Net als in de eerste versie van de iOS applicatie wilde ik de logs van de gebruiker 'on device' opslaan. Voor persistence heb ik naar meerdere opties gekeken

- [**Room**](https://developer.android.com/training/data-storage/room/) – Dit is de door Google ontwikkelde persistence library. Het is een abstractie laag over SQLite, net als CoreData op iOS. Deze library is vrij nieuw (released op Google IO 2017). Ik vond de tutorials vrij onduidelijk, dus heb verder gekeken naar een andere oplossing.
- [**OrmLite**](http://ormlite.com/sqlite_java_android_orm.shtml) – Ook dit is een abstractie bovenop SQLite. Hiervan kon ik helaas geen goede voorbeelden vinden met Kotlin.
- [**Realm**](https://realm.io/products/realm-database) – Dit is de library die ik uiteindelijk gekozen heb. In tegenstelling tot de andere libraries is dit niet gebasseerd op SQLite. De realm database maakt gebruikt van een object database. Er waren hier genoeg resources online over te vinden. Vandaar dat ik dit gebruikt heb.

In de [`ParkhopApplication`]() class initialiseer ik de Realm database.

```java
public class ParkhopApplication extends Application {
    private static ParkhopApplication sInstance;
    private RequestQueue mRequestQueue;

    @Override
    public void onCreate() {
        super.onCreate();

        mRequestQueue = Volley.newRequestQueue(this);
        sInstance = this;

        Realm.init(this);
        RealmConfiguration config = new RealmConfiguration
                .Builder()
                .deleteRealmIfMigrationNeeded()
                .build();
        Realm.setDefaultConfiguration(config);
    }

    public synchronized static ParkhopApplication getShared() {
        return sInstance;
    }

    public RequestQueue getRequestQueue() {
        return mRequestQueue;
    }
}
```

Om een class op te slaan in de Realm database hoef je enkel `RealmObject` te subclassen.

```kotlin
open class JournalEntry: RealmObject() {
    var date: Date = Date()
    var rideName: String = ""
    var parkName: String = ""
    var thumbnailUrl: String = ""
}
```

Het persisten van een object is net zo eenvoudig

```kotlin
val entry = JournalEntry()

...

val realm = Realm.getDefaultInstance()
realm.use { realm ->
    realm.executeTransaction { realm -> realm.copyToRealm(entry) }
}
```
