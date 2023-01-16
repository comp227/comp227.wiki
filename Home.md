Welcome to the comp227 wiki!

Just putting in some notes about the plantuml diagrams generated
Here's the first one

```
@startuml
skinparam sequenceMessageAlign center
Browser -> Server : HTTP GET https://227demo.djosv.com
Browser <-- Server : HTML-code
Browser -> Server : HTTP GET https://227demo.djosv.com/travel.jpg
Browser <-- Server : image

note over Browser
 browser displays a page
 with image embedded
end note
@enduml
```