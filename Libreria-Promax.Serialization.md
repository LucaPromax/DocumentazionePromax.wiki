<a id="home"></a>Questa libreria permette la serializzazione dei dati in formato <b>XML</b> oppure <b>JSON</b>. <br>
Dalla lista seguente potete scaricare la dll della libreria per le seguenti versioni di framework:
<ul><a href="./Bin/Promax.Serialization/Promax.Serialization.dll">.NET Framework 4.5 o superiore</a></ul>
L'utilizzo è molto semplice, di seguito vengono descritte le modalità per la serializzazione e la deserializzazione. Per l'utilizzo della libreria:<br>
<ul><a href="#description">Descrizione degli oggetti della libreria</a></ul>
<ul><a href="#serialization">Serializzazione di un oggetto</a></ul>
<ul><a href="#deserialization">Deserializzazione di un oggetto</a></ul>

<H1><a id="description">Descrizione degli oggetti di libreria</a><a href="#home"><img src="./Images/return.png" width="12" height="12" alt="home"/></a></H1>
Nella libreria sono presenti le classi e le interfacce atte alla gestione della serializzazione. Le classi da utilizzare sono:
<ul><b>Promax.Serialization.PxSerializerFactory</b> - Classe per la creazione dell'oggetto di serializzazione voluto</ul>
<ul><b>Promax.Serialization.PxSerializerLogger</b> - Classe con soli metodi statici per la gestione del log dei dati della libreria</ul>
Per quanto riguarda le interfacce, quelle presenti e da utilizzare sono:
<ul><b>Promax.Serialization.IPxSerializer&lt;T&gt;</b> - Interfaccia dell'oggetto di serializzazione</ul>
<ul><b>Promax.Serialization.IPxSerializerLogger</b> - Interfaccia dalla quale derivare una classe personalizzata per la ricezione dei dati del log della libreria</ul> 

<H2>Classe PxSerializerFactory</H2>
Questa classe contiene solo il metodo 
<pre>
  ///
  /// Creazione del gestore della serializzazione
  ///
  /// T - Tipo di dato da serializzare
  /// name - Nome del gestore
  //
  /// Restituisce l'oggetto creato o null
  public static IPxSerializer&lt;T&gt; CreateSerializer&lt;T&gt;(string name);
</pre>
che deve essere richiamato per la creazione dell'oggetto di serializzazione. I parametri sono:
<ul><b>name</b> - Nome del tipo di serializzazione desiderata. I valori permessi al momento sono:
<li><b>XML</b></li>
<li><b>JSON</b></li>
</ul>
Per l'utilizzo vedere i paragrafi della serializzazione e deserializzazione

<H2>Classe PxSerializerLogger</H2>
Questa classe contiene i seguenti metodi: 
<pre>
  ///
  /// Log dei dati per un errore fatale
  ///
  /// message - Messaggio del log
  /// data - Dato del log, tipicamente l'eccezione
  public static void LogFatalError(string message, object data);

  ///
  /// Log dei dati per un errore
  ///
  /// message - Messaggio del log
  /// data - Dato del log, tipicamente l'eccezione
  public static void LogError(string message, object data);

  ///
  /// Log dei dati per un warning
  ///
  /// message - Messaggio del log
  /// data - Dato del log, tipicamente l'eccezione
  public static void LogWarning(string message, object data);

  ///
  /// Log dei dati di informazione
  ///
  /// message - Messaggio del log
  /// data - Dato del log, tipicamente l'eccezione
  public static void LogInfo(string message, object data);
</pre>
che deve essere richiamato per la creazione dell'oggetto di serializzazione. I parametri sono:
<ul><b>name</b> - Nome del tipo di serializzazione desiderata. I valori permessi al momento sono:
<li><b>XML</b></li>
<li><b>JSON</b></li>
</ul>
Per l'utilizzo vedere i paragrafi della serializzazione e deserializzazione<br>
Le proprietà della classe sono:<br>
<pre>
  ///
  /// Interfaccia per il logger della libreria
  ///
  public static IPxSerializerLogger Logger
  {
    set;
    get;
  }
</pre>
Questa interfaccia deve essere assegnata al gestore del log per poter ricevere i dati dei logs della libreria. I metodi dell'interfaccia sono i seguenti:<br>
<pre>
  ///
  /// Log di un errore fatale
  ///
  /// message - Messaggio del log
  /// data - Dato del log, tipicamente l'eccezione
  void LogFatalError(string message, object data);

  ///
  /// Log di un errore
  ///
  /// message - Messaggio del log
  /// data - Dato del log, tipicamente l'eccezione
  void LogError(string message, object data);

  ///
  /// Log di un warning
  ///
  /// message - Messaggio del log
  /// data - Dato del log, tipicamente l'eccezione
  void LogWarning(string message, object data);

  ///
  /// Log per informazione
  ///
  /// message - Messaggio del log
  /// data - Dato del log, tipicamente l'eccezione
  void LogInfo(string message, object data);
</pre>
L'interfaccia deve essere implementata da una classe personalizzata e per poterla utilizzare questo e il codice di esempio:
<pre>
  public class LoggerData : IPxSerializerLogger
  {
    public void LogFatalError(string message, object data)
    {
      Console.WriteLine(message);
    }

    void LogError(string message, object data)
    {
      Console.WriteLine(message);
    }

    void LogWarning(string message, object data)
    {
      Console.WriteLine(message);
    }

    void LogInfo(string message, object data)
    {
      Console.WriteLine(message);
    }
  }

  public class Program
  {
    public static Main()
    {
      LoggerData ld = new LoggerData();
      PxSerializerLogger.Logger = ld;
      ...
    }
  }
</pre>

<H1><a id="serialization">Serializzazione di un oggetto</a><a href="#home"><img src="./Images/return.png" width="12" height="12" alt="home"/></a></H1>
I passi da seguire per la serializzazione di un oggetto sono i seguenti:<br>

<H2>1 - Creazione dell'oggetto</H2><br>
L'oggetto che dovrà essere serializzato dovrà essere scritto come un qualunque oggetto .NET con le proprietà pubbliche sia per <b>set</b> che per <b>get</b>. Se si sceglierà di serializzarlo in formato <b>JSON</b>, le proprietà dovranno avere l'attributo <b>JsonMember</b>. Un esempio di oggetto può essere questo:<br>
<pre>
public class Container
{
  [JsonMember("Person")]
  public Person Person;
  [JsonMember("PersonList")]
  public List<Person> PersonList;
  [JsonMember("IntegerList")]
  public List<int> IntegerList;
  [JsonMember("IntegerArray")]
  public int[] IntegerArray;
  [JsonMember("StringValue")]
  public string StringValue;
  [JsonMember("BoolValue")]
  public bool BoolValue;
  [JsonMember("IntegerValue")]
  public Int32 IntegerValue;
  [JsonMember("DoubleValue")]
  public double DoubleValue;
  [XmlIgnore]
  public string NotSerializedString;
}
</pre>
L'oggetto può contenere anche altri oggetti al suo interno o liste di oggetti ed array oltre ai tipi base del linguaggio. Per gli attributi delle proprietà, possono anche essere utilizzati gli attributi standard per il formato <b>XML</b>.<br>Se non si volesse serializzare una proprietà nel formato <b>JSON</b>, non si dovrà mettere l'attributo <b>JsonMember</b>.Gli attributi definiti nella libreria per la serializzazione <b>JSON</b> sono:
<ul><b>JsonMember</b> - Utilizzato per dare un nome per il salvataggio del dato</ul>

<H2>2 - Serializzazione in formato testo</H2><br>
Per la serializzazione di un oggetto in formato testo, si deve utilizzare il seguente codice:<br>
<pre>
// Creazione della classe di serializzazione
IPxSerializer&lt;Container&gt; ser = PxSerializerFactory.CreateSerializer&lt;Container&gt;("XML");
// Serializzazione dell'oggetto
string txt = ser.SerializeToText(c1);
</pre>
Dove <b>Container</b> è il tipo dell'oggetto da serializzare<br>

<H2>3 - Serializzazione in file</H2><br>
Per la serializzazione di un oggetto in un file, si deve utilizzare il seguente codice:<br>
<pre>
// Creazione della classe di serializzazione
IPxSerializer&lt;Container&gt; ser = PxSerializerFactory.CreateSerializer&lt;Container&gt;("XML");
// Serializzazione dell'oggetto
ser.SerializeToFile(c1, filename);
</pre>
Anche in questo caso <b>Container</b> è il tipo dell'oggetto da serializzare<br>

<H1><a id="deserialization">Deserializzazione di un oggetto</a><a href="#home"><img src="./Images/return.png" width="12" height="12" alt="home"/></a></H1>
I passi da seguire per la deserializzazione di un oggetto sono i seguenti:<br>

<H2>1 - Creazione dell'oggetto</H2><br>
La creazione dell'oggetto è la medesima della serializzazione

<H2>2 - Deserializzazione da formato testo</H2><br>
Per la deserializzazione di un oggetto dal formato testo, si deve utilizzare il seguente codice:<br>
<pre>
// Creazione della classe di deserializzazione
IPxSerializer&lt;Container&gt; ser = PxSerializerFactory.CreateSerializer&lt;Container&gt;("XML");
// Deserializzazione dell'oggetto
Container c1 = ser.DeserializeFromText(txt);
</pre>

<H2>3 - Deserializzazione in file</H2><br>
Per la deserializzazione di un oggetto da un file, si deve utilizzare il seguente codice:<br>
<pre>
// Creazione della classe di deserializzazione
IPxSerializer&lt;Container&gt; ser = PxSerializerFactory.CreateSerializer&lt;Container&gt;("XML");
// Serializzazione dell'oggetto
Container c1 = ser.DeserializeFromFile(filename);
</pre>