Namespace `DAVID.CodeAnnotations` obsahuje atributy popisující z pohledu jádra významné vlastnosti tříd a metod. 

# ImmutableAttribute
Označuje objekty, které jsou po dobu své životnosti neměnné. Označení v tuto chvíli nenese žádnou logiku, do budoucna se počítá s kontrolami, aby objekty předávané mezi klienty a serverem byly immutabilní.

Zodpovědnost za immutabilnost objektu nese autor třídy a označení `Immutable`.

# SingletonAttribute
Označuje konkrétní třídu jako návrhový vzor Singleton. Toto označení má smysl zejména pro objekty předávané jádru při startu nebo prvním použití z dalších modulů dynamickým linkováním. `Singleton` objekt by měl mít výhradně privátní konstruktory, aby nebylo možné tvořit objekty jinou cestou, než pomocí factory metody.

Zodpovědnost za aplikování návrhového vzoru Singleton a jeho označení nese autor třídy.

Třída označená jako `Singleton` by měla obsahovat `static public` metodu nebo property označenou atributem `FactoryMethod`.

Požívá se zejména pro dynamické linkování závislých modulů pro dependency injection.

# FactoryMethodAttribute
Označuje factory metodu nebo property, používanou pro tvorbu objektu určitého typu z jádra. Může být využita s atributem `Singleton` označujícím celou třídu jako singleton.

Atribut `FactoryMethod` má konstruktor s jedním parametrem. Tento parametr označuje pro tvorbu jakého typu z jádra je metoda určena.

Příkladem nechť je `IWebSocketServer`. Tento interface je umístěn v jádře, ale implementace je v závislém modulu načítaném podle konfigurace. V závislém projektu existuje třída `WebSocketServer:IWebSocketServer` označena atributem `Singleton` a její `public static WebSocketServer GetInstance()` factory metoda označená jako `[FactoryMethod(typeof(IWebSocketServer))]`. Jádro v tomto případě ví, že chce-li vytvořit singleton třídy implementující `IWebSocketServer`, má využít tuto `Singleton` třídu a `FactoryMethod` která vytváří objekt typu `IWebSocketServer`.

Stejná metoda může být označena více atributy `FactoryMethod` v případě, kdy se předpokládá vytváření objektů více různých typů stejnou metodou. 