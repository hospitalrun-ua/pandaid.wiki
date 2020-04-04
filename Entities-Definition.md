_This page describes entities with the project is base on_

**Organization** -  non-profit organization that would like to coordinate or offer help, responsible for providing the requests for supplies from different hospitals / medical organization.  (ex. UNICEF / Patients Ukraine/ Свої/ RNBO volunteers)

**Beneficiary** - hospital or medical organization, which requires supplies. Can they create their own requests on the platform (maybe not the 1st version, but not locked)

**User:Supervisor** - Employee of organization, who is responsible for a certain number of requests. Manages, controls and reviews the requests for supplies.

**User:Volunteer** - person or organization, which provides the supplies

**User:Administrator** - system(web-site) admin

**SupplyRequest** - request of a specific item from Beneficiary.

**SupplyRequest:State** - What happens at the current moment with the order. 

![Data Schema](https://www.plantuml.com/plantuml/img/lLHDJyCm33sJNn5nGPeqVi2442108866-3g0E6IDLqLguv6uYB7ntt4SHijOkS6fzRFpthFpSH3916hgIgaTVUOyyUS10ceCUknXQud38KCdhwQWQfwXfK2hgalZvrllkOpJBPJB1dgeFPBsJSKQuCdHN6-FGscyUpFaq6zh4tbLgHTAwu6pUiJ5zGI2tjihmKCm17P_dvDCo1NUrC0r1A_4eOLO13TBH2rOe2Ss74VwyKczjx97J3TrXJDXBgeJyAAwYNXWR80OEq1bg49Vhko9stWLt0iR7Ea9OWN6_w9-5o6CRfePX1SNCOY3XkFMmhg7971Oa2ZOLcATynwhnXFmn38dn_rjRMJiDtqDpmr4EYUeXJp0SpztWUoZEny-NTGmvuryJpZHCxM_LEnmZwTJo8F7zDVXxIMI9PlPEavJ0LnWkNBClorvfZeDMAzF8cTkSHrlqhRgjBcxpYQWHkkc3konJ8rSpRgcdltexPiFwV4VdQXqYzFpi5p8mPOuFGsuI5VjAyqXZqYbszS9qpv_Biu3p0WA8gqeETdBJ9YHl8sVorRzAdK0tigZzW40)

Diagram PlantUML code
```
@startuml

' Hint
' Zero or One	|o--
' Exactly One	||--
' Zero or Many	}o--
' One or Many	}|--
' * - not null

entity "Organization" as org {
  *id : number <<generated>>
  --
  *name : text
  description : text
  contacts: []
}

entity "Beneficiary" as ben {
  --
  *name : text
  *adress : text
  *latlong: number
  *isPrivate: boolean
  contacts: []
}

entity "User:Supervisor" as uSup {
  --
   *name : text
   *isActivated: boolean
}

entity "User:Volunteer " as uVol {
  --
  *name : text
  *isActivated: boolean
  contacts: []
}

entity "RequestItem" as req {
  --
  *name : text
  *count: number
  *status: StatusEnum
  *isPrivate: boolean
}

entity "RequestItem" as req {
  --
  *name : text
  *count: number
  *status: StatusEnum
}

entity "Offer" as offer {
  --
  *count: number
  *status: OfferStatusEnum
}

entity "RequestItemStateLog" as reqLog {
  --
  statusFrom: StatusEnum
  *statusTo: StatusEnum
  *user: User.id
  *modifiedDate: timestamp
}

entity "OfferStateLog" as offerLog {
  --
  statusFrom: StatusEnum
  *statusTo: StatusEnum
  *user: User.id
  *modifiedDate: timestamp
}


org ||--|{ uSup
org }o--o{ ben
org ||--o{ req
ben ||--o{ req
req ||--|{ reqLog
req |o--|{ offer
uVol |o--o{ offer
offer ||--|{ offerLog

@enduml
```