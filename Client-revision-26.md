# Protocol Notes

### Handshake Packet Flow
--------------------------
Server->Client  [HELLO - @@|0]            with contents: @@  
Client->Server  [INIT_CRYPTO - CN|206]    with contents:    

Server->Client [CRYPTO_PARAMETERS DU|277] with contents: DUH   
Client->Server [GENERATEKEY - _R|2002]    with contents: B@5AFC74883D611F31C76BC1E94B1D23B2DCF57477A6060867BE18E24F9DB0234BDDC337E477A1439B9564BBEEBE5696CC384EDBC9AC613643AA7CC198F1D5C97F   

Server->Client [ENDCRYPTO - DV|278]       with contents: DV  
Client->Server [VERSIONCHECK - RR|1170]   with contents: YdA@@@Vexternal_variables.txt   
Client->Server [UNIQUEID - Lm|813]        with contents: @Q10065874256992021   
Client->Server [GET_SESSION_PARAMETERS - \Y|1817] with contents:    



# General Notes 
### Updates in v26
* Using the new 'Badge edit' window, players could now set up to 5 badges to display in the Inf-o-matic around their Habbo, alongside the 1 group badge allowed. When a player hovered over a badge in the Inf-O-Matic, it would display a bit of information about it and the badge title.
* Sulake also added a brand new achievements system with the ability to earn badges. Along with basic achievements, there were five more which had different stages to them.
* The classic Gaming Lobbies made a return to the hotel.
* The ability to set the time length of a game (2, 3 or 5 minutes) was re-introduced.
* If a team didn't have enough players to be able to start a game, they would now be sent to a different game to join one of the other teams, rather than simply being kicked out of the game as in previous versions.
* The Doctor's Stethoscope, the Doctor's Mask and the Disguise mask were added to the clothing section.

(According to [habbox wiki](https://www.habboxwiki.com/Hotel_Versions_(V21-V30)#V26))