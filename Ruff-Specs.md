Cockatice EDH Deck Building Assist Tool

//Summary

The Cockatice GUI allows a user to compose a deck list by selecting cards from a monolithic database in the form of a (really long) list. Subsets of unique decks will have cards in common, namely lands. Therefore, the purpose of this project is to streamline subsequent deck building by providing the user a more comprehensive procedural method of creating a deck list on Cockatice. Further infomation in //Background section at the bottom.

//Requirements -- Generally Speaking

- User can specify the color identity of a new deck list
- System will populate the deck list with lands applicable in a chosen color identity
- User can specify deck archetype, i.e. tribal and play style
- System will populate the deck list with cards applicable in a chosen archetype that also fit with a chosen color identity

//Requirements -- Specific

(I forgot how to do this)

//Background

-- Key Terms
    
    - Color Identity; The Color Identity of a card refers to the presence of unique mana symbols in a card's mana cost and rules text. So far, the only relationship between any two cards' color identities is inclusion- whether a set of colors in one card's color identity is also in another card's set. There are 32 possible color identities, including colorless.

    - Land; It's safe to say that at least 98% of decks that will be built will include lands, the same of which are used in all decks of the corresponding color identity. Therefore, this was the inspiration of this project.

    - Card Name; Each card has a unique name.

    - Deck List; A list of card names.

    - Card Attributes; Each card has the following attributes, Card Name, Mana Cost, Type, Rules Text, Color Identity, and Rarity.

    - Archetype; Refers to various conventions of deck building. Decks have a mix of play styles, including aggressive, control, and combo. Cards in decks may have key characteristics in common, for example creature type in tribal decks.

    - Staple; Refers to commonly used cards within decks of a certain archetype and color identity.

    - Card Function; Informal term referring to cards based on the role they fill in a deck's strategy. Common funtions include aggro, lord, utility, ramp, removal, wincon or bomb, card quality, and recursion.