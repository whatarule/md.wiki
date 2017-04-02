Sample Elm application wirh "Improvements"
=
- [from Elm Tutorial][tutorial]

[tutorial]: https://www.elm-tutorial.org/en/

### [List of "Improvements"][improvements] ###
- Create and delete players
- Change the name of a player
- Show an error message when an Http request fails
- Optimistic updates
- Validations
- Add perks and bonuses

[improvements]: https://www.elm-tutorial.org/en/09-conclusion/01-improvements.html

# Overview
- Picking up main additional codes for each feature.
- Entire structure was adjusted for additions with extra codes.

[edit]: https://github.com/whatarule/elm/tree/master/tutorial/application/src/Players/Edit.elm
[list]: https://github.com/whatarule/elm/tree/master/tutorial/application/src/Players/List.elm
[model]: https://github.com/whatarule/elm/tree/master/tutorial/application/src/Model.elm
[update]: https://github.com/whatarule/elm/tree/master/tutorial/application/src/Update.elm
[commands]: https://github.com/whatarule/elm/tree/master/tutorial/application/src/Commands.elm

### Create and delete players
- Change save Cmd to be able to use other HTTP methods
```elm
savePlayerRequest : Method -> Player -> Http.Request Player
savePlayerRequest method player =
  let ( methodStr, decoder, urlId ) = case method of
        Patch-> ( "PATCH", playerDecoder, player.id )
        Post -> ( "POST", playerDecoder, "" )
        Delete -> ( "DELETE", Decode.succeed player, player.id )
  in Http.request {
        body = player
          |>  playerEncoder
          |>  Http.jsonBody
    ,   expect = Http.expectJson decoder
    ,   headers = [ ]
--  ,   method = "PATCH"
    ,   method = methodStr
    ,   timeout = Nothing
    ,   url = playerUrl urlId
    ,   withCredentials = False
    }

```
[on "src/Commands.elm"][commands]

### Change the name of a player
- Add "formName", based on "formLevel"
```elm
formName : Player -> Html Msg
formName player =
  div [ class "clearfix py1" ] [
    div [ class "col col-5" ]
        [ text "Name" ]
  , div [ class "col col-7" ] [
      span [ class "h2 bold" ]
           [ text player.name ]
    , input [
        class "ml1 h1"
      , placeholder player.name
      , onInput ( Msgs.ChangeName player )
      ] []
    ]
  ]
```
([on "src/Players/Edit.elm"][edit])

