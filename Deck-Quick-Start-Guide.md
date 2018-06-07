# Quick Start

## Installation

Install deck simply by including `deck.c` and `shuffle.c` in your source tree.
The `Makefile` also contains a target for building a static library, and can be embedded 
into you application.

## Basics

### Creating a Deck

The `deck` structure is the basic represenation of a playing card deck.
To create a new card deck, you must first allocate space for a deck in your program. 
To do this, use the `deck_alloc` function.
```c
deck *my_deck;
my_deck = deck_alloc();
```

Once a deck has been allocated, it can be filled with cards. The function `deck_fill` fills a deck with a standard 52 card deck.
```c
deck_fill(my_deck);
```

### Deck Operations

There are several actions that can be done to a deck of cards. 

#### Shuffling

First and foremost, you will likely want to shuffle your deck.

To simulate a standard card shuffle, you can use the `deck_riffle_shuffle` function.

```c
deck_riffle_shuffle(my_deck);
```

> *Tip:* For a deck that has just been filled, call this method multiple times for best results.


