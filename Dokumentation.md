# Dokumentation: Webseite "Oberwinterthurer Wald"

## Ziel des Projekts
Das Ziel dieses Projekts war die Erstellung einer Webseite, die den Oberwinterthurer Wald vorstellt. Sie soll die natürliche Schönheit, Geschichte, Flora und Fauna sowie touristische Attraktionen des Waldes auf ansprechende Weise präsentieren.

## Zielgruppe
Die Webseite wurde ohne eine spezifische Zielgruppe entworfen. Sie richtet sich an alle, die sich für Natur, Geschichte und Outdoor-Aktivitäten interessieren.

## Funktionen der Webseite
Die Webseite bietet folgende Kernfunktionen:

1. **Navigationsleiste**: Eine übersichtliche Navigation, um zwischen den Hauptbereichen der Webseite zu wechseln:
   - Home
   - Über den Wald
   - Flora und Fauna
   - Nutzung und Sehenswürdigkeiten

2. **Hintergrundanimationen und Scroll-Effekte**:
   - Dynamische Anpassung des Hintergrunds basierend auf dem Scroll-Verhalten des Benutzers.

3. **Karussells für Flora, Fauna und Sehenswürdigkeiten**:
   - Ein interaktives Karussell zur Darstellung von Attraktionen, Flora und Fauna mit Bildern und Beschreibungen.

4. **Historische Informationen**:
   - Ein Abschnitt, der die Geschichte des Waldes und seiner Umgebung beleuchtet, unterstützt durch Bilder.

5. **Responsive Gestaltung**:
   - Die Webseite ist für verschiedene Bildschirmgrössen optimiert.

## Technischer Überblick
### Technologien
Die Webseite wurde mit den folgenden Technologien entwickelt:
- **React.js**: Für die komponentenbasierte Architektur.
- **CSS mit Tailwind**: Für das Styling und die Animationen.
- **JavaScript**: Für die Interaktivität der Karussells und Scroll-Effekte.

### Komponentenstruktur
Die Webseite besteht aus mehreren Hauptkomponenten:

1. **HomePage**: Die zentrale Komponente, welche die Struktur der Webseite definiert.
2. **Navigation**: Die Navigationsleiste für die verschiedenen Abschnitte.
3. **Karussell-Komponenten**: 
   - AttractionCarousel
   - FaunaCarousel
   - FloraCarousel
4. **Dynamische Hintergrundlogik**: Implementiert durch den Scroll-Handler.

### Code-Ausschnitte
#### Navigation
Die Navigation ermöglicht Benutzern einen einfachen Zugang zu den verschiedenen Abschnitten der Webseite:
```jsx
<nav className="flex flex-row w-full bg-green-700 border-black border-2 text-white">
  <a href="#home" className="py-2 px-6 w-1/4 hover:border-b-2 hover:border-white hover:bg-green-600 transition-all">Home</a>
  <a href="#story" className="py-2 px-6 w-1/4 hover:border-b-2 hover:border-white hover:bg-green-600 transition-all">Über den Wald</a>
  <a href="#life" className="py-2 px-6 w-1/4 hover:border-b-2 hover:border-white hover:bg-green-600 transition-all">Flora und Fauna</a>
  <a href="#tourism" className="py-2 px-6 w-1/4 hover:border-b-2 hover:border-white hover:bg-green-600 transition-all">Nutzung und Sehenswürdigkeiten</a>
</nav>
```

#### Karussell für Sehenswürdigkeiten
Das Karussell zeigt die wichtigsten Attraktionen des Oberwinterthurer Waldes:
```jsx
const handleNext = () => {
  setActiveIndex((prevIndex) => (prevIndex + 1) % attractionCardData.length);
};

const handlePrev = () => {
  setActiveIndex((prevIndex) => (prevIndex - 1 + attractionCardData.length) % attractionCardData.length);
};

return (
  <div className="relative w-1/2 flex justify-center items-center">
    {attractionCardData.map((item, index) => {
      const offset = (index - activeIndex + attractionCardData.length) % attractionCardData.length;
      const scale = Math.pow(0.8, Math.abs(offset));

      return (
        <div
          key={index}
          className="absolute w-2/3 rounded-lg shadow-md transition-transform duration-500"
          style={{ transform: `translateX(${offset * 60}px) scale(${scale})` }}
        >
          <img src={item.image} alt={item.title} className="rounded-lg" />
          <h3 className="text-xl font-semibold text-center">{item.title}</h3>
          <p>{item.text}</p>
        </div>
      );
    })}
  </div>
);
```

#### Dynamischer Hintergrund
Der Hintergrund der Webseite ändert sich basierend auf dem Scroll-Verhalten:
```jsx
useEffect(() => {
  const handleScroll = () => {
    const scrollY = window.scrollY;
    const windowHeight = window.innerHeight;
    const progress = scrollY / windowHeight;

    if (progress >= 0 && progress <= 1.8) {
      const grayscaleValue = Math.min(progress, 1);
      setBackgroundClass(`grayscale-${grayscaleValue}`);
      setBackgroundColor('transparent');
    } else {
      setBackgroundClass('grayscale-0');
      setBackgroundColor('white');
    }
  };

  window.addEventListener('scroll', handleScroll);
  return () => window.removeEventListener('scroll', handleScroll);
}, []);
```

## Inhalte der Webseite
### Sehenswürdigkeiten
- **Vitaparcours**: Ein beliebter Sportparcours durch den Wald.
- **Restaurant Goldenberg**: Ein historisches Gebäude, das heute als Ausflugsrestaurant dient.
- **Das Bäumli**: Eine Aussichtsterrasse mit einem beeindruckenden Blick auf Winterthur.

### Flora und Fauna
Die Webseite stellt ausgewählte Tiere und Pflanzen des Oberwinterthurer Waldes vor:

#### Tiere
- **Rothirsch**: Ein majestätisches Wildtier mit beeindruckendem Geweih.
- **Murmeltier**: Ein Nagetier, bekannt für seinen Winterschlaf und Warnrufe.
- **Steinadler**: Ein grosser Greifvogel und Symbol für Freiheit.

#### Pflanzen
- **Wald-Geissbart**: Eine zierende Staude mit weissen Blüten.
- **Kornelkirsche**: Ein Laubstrauch mit essbaren Früchten.
- **Fichte**: Ein wirtschaftlich bedeutender Nadelbaum.

## Fazit
Die Webseite "Oberwinterthurer Wald" kombiniert modernes Webdesign mit einer informativen Darstellung der Natur- und Kulturschätze der Region. Sie bietet eine interaktive und ästhetische Plattform, um die Schönheit und Geschichte des Waldes einem breiten Publikum näherzubringen.
