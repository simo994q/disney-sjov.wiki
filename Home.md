# Kodedokumentation
## Globale variabler
    myPage: number: current side for vis alle funktioner

## CSS id classes
    showAllButton

## setUpShowAllButton
    Find vis alle knappen i DOM med id = "showAllButton"
    Reset myPage til 1
    addEventListener skal kalde fetchCharacterPage()

## fetchCharacterPage()
    Kald loadingScreen()
    Fetch fra API baseret på myPage URI https://api.disneyapi.dev/characters?page=myPage // Template string
    Hvis vi har data så kald showCharacterPage(data) med det data vi har fået
    Kald setupNavButtons()
    Hvis vi ikke har data så vis bruger at der gik noget galt kald showError("Fejl 40")

## setupNavButtons