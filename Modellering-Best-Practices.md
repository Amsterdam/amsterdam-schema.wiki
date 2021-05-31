* Geen meerdere representaties voor identieke data
  Indien er velden zijn met een basisrepresentatie is het niet gewenst dat er andere velden zijn met dezelfde informatie in een andere weergavevorm; zoals bijvoorbeeld zowel een GeoJSON geometrie als een WKT geometrie. Dit levert duplicatie op en daarmee ook de mogelijkheid op inconsistentie en verwarring. Indien andere representaties gewenst zijn kan dit in sommige gevallen automatisch geleverd worden door de API (CRS negotiation bijvoorbeeld) en in andere gevallen zal de afnemer zelf de conversie moeten doen.
  
