## Player

| Responsibilities                                                                                  | Collaborators               |
| ------------------------------------------------------------------------------------------------- | --------------------------- |
| Scan QR codes and record a photo and geolocation of either location or object | QRCode |
| View my profile, scores and scanned QR codes              | Leaderboard |
| Remove my QR codes | Social |
| Ability to view other players profiles | Shop |
| Ability to comment on my QR codes |  | 
| Browse QR codes that other players have scanned |
| Purchase crates from shop | 
| Complete weekly quests and be rewarded upon completion |

## QRCode

| Responsibilities                                                                                  | Collaborators               |
| ------------------------------------------------------------------------------------------------- | --------------------------- |
| Have a unique human readable  name | Player |
| Have a score | Database |
| Have a rarity |  Profile | 
| Generate a visualization | 
| Hash the QR code |

## Leaderboard 

| Responsibilities                                                                                  | Collaborators               |
| ------------------------------------------------------------------------------------------------- | --------------------------- |
| Retrieve the nth ranked player by score | Player |
| Retrieve the nth ranked QRCode | QRCode |
| Filter out rankings based of friendships of any player | Social |


## Social 

| Responsibilities                                                                                  | Collaborators               |
| ------------------------------------------------------------------------------------------------- | --------------------------- |
| Connect players with other players as friends | Player | 
| Ability to add friends | Leaderboards | 


## Shop 

| Responsibilities                                                                                  | Collaborators               |
| ------------------------------------------------------------------------------------------------- | --------------------------- |
| Ability to sell crates for points | Player |
| Changes players points | |  


## Quests
| Responsibilities                                                                                  | Collaborators               |
| ------------------------------------------------------------------------------------------------- | --------------------------- |
| Ability to award players with points | Player |
| Generate new quests weekly | |  
  