# All of the things

As of 2016-11-17

---

The API is public now at `http://www.improvdatabase.com`

Primarily right now the API is set up to give a list of games:

`GET: /api/game`

``` javascript
Game {
    GameID: number; // a simple int
    DateModified: string;  // ISO string
    DateAdded: string; 
    Description: string; // could contain HTML
    DurationID: number; // points to an item in the Duration table (/api/duration)
    PlayerCountID: number;  // points to an item in the Player Count table (/api/playerCount)
    AddedUserID: number; // points to a user in the users table (they're all 1 right now, because there's only one user)
    ModifiedUserID: number;
    ParentGameID: number; // currently unused, but eventually the idea is that games can refer up to similar games
    AddedFirstName: string; // for convenience the API gets the name of the user who added and modified the game
    AddedLastName: string;
    ModifiedFirstName: string;
    ModifiedLastName: string;
}
```

However, the complicated thing is that games can have multiple names (different groups call the same game different things, or there are regional differences, etcetera). You have to also get the names:

`GET: /api/name`

``` javascript
Name {
    NameID: number; // a simple int
    GameID: number; // points to the Game that this is a name of
    Name: string; // the actual name
    Weight: number; // users will be able to vote on the name they prefer, so the most common name will be at the top - use the highest stored value
    DateAdded: string; // ISO string
    DateModified: string;
    AddedUserID: number; // an ID on the user table
    ModifiedUserID: number;
}
```

The name objects all have a GameID property which points to one of the games.

Therefore, to effectively get a list of games, you have to do as follows (see `/src/ts/app/service/game-database.service.ts` for a real example):


```
get "/api/game" and "/api/name" and "/api/tagGame"
     => names[], games[], tagGames[]

     . . . then, for each game in games[] {
               game.Names = names[] where name.GameID == game.GameID  => sort by name.Weight

               game.TagGames = tagGames[] where tagGame.GameID == game.GameID
          }

```

Then you can sort by names.

Note that this also includes the TagGame items - `GET: /api/tagGame`:

``` javascript
TagGame {
    TagGameID: number;
    TagID: number;
    GameID: number;
    DateAdded: string;
    AddedUserID: number;
    ModifiedUserID: number;
}
```

This table enables the many to many relationship between Tags and Games. Now you can fetch the tags: `GET: /api/tag`

``` javascript
Tag {
    TagID: number;
    Name: string;  // the text for the tag
    Description: string; // currently descriptions aren't used, but they might be some day
    DateAdded: string;
    AddedUserID: number;
    ModifiedUserID: number;
}
```

---

## The Database

The database contains the following tables:

### game
``` sql
CREATE TABLE game
(
  "GameID" serial NOT NULL,
  "DateModified" timestamp without time zone NOT NULL,
  "DateAdded" timestamp without time zone NOT NULL,
  "Description" text,
  "DurationID" integer,
  "PlayerCountID" integer,
  "AddedUserID" integer NOT NULL,
  "ModifiedUserID" integer NOT NULL,
  "ParentGameID" integer,
  CONSTRAINT game_pkey PRIMARY KEY ("GameID")
)
```

### name
``` sql
CREATE TABLE name
(
  "NameID" serial NOT NULL,
  "GameID" integer NOT NULL,
  "Name" character varying(50) NOT NULL,
  "Weight" integer NOT NULL,
  "DateAdded" timestamp without time zone NOT NULL,
  "DateModified" timestamp without time zone NOT NULL,
  "AddedUserID" integer NOT NULL,
  "ModifiedUserID" integer NOT NULL,
  CONSTRAINT name_pkey PRIMARY KEY ("NameID")
)
```

### playercount
``` sql
CREATE TABLE playercount
(
  "PlayerCountID" serial NOT NULL,
  "Name" character varying(50) NOT NULL,
  "Description" text,
  "Min" integer,
  "Max" integer,
  "DateAdded" timestamp without time zone NOT NULL,
  "DateModified" timestamp without time zone NOT NULL,
  "AddedUserID" integer NOT NULL,
  "ModifiedUserID" integer NOT NULL,
  CONSTRAINT playercount_pkey PRIMARY KEY ("PlayerCountID")
)
```

### duration
``` sql
CREATE TABLE duration
(
  "DurationID" bigserial NOT NULL,
  "Name" character varying(50) NOT NULL,
  "Description" text,
  "Min" integer,
  "Max" integer,
  "DateAdded" timestamp without time zone NOT NULL,
  "DateModified" timestamp without time zone NOT NULL,
  "AddedUserID" integer NOT NULL,
  "ModifiedUserID" integer NOT NULL,
  CONSTRAINT duration_pkey PRIMARY KEY ("DurationID"),
  CONSTRAINT "duration_Name_key" UNIQUE ("Name")
)
```

### tag
``` sql
CREATE TABLE tag
(
  "TagID" serial NOT NULL,
  "Name" character varying(50) NOT NULL,
  "Description" text,
  "DateAdded" timestamp without time zone NOT NULL,
  "AddedUserID" integer NOT NULL,
  "ModifiedUserID" integer NOT NULL,
  CONSTRAINT tag_pkey PRIMARY KEY ("TagID"),
  CONSTRAINT "tag_Name_key" UNIQUE ("Name")
)
```

### taggame
``` sql
CREATE TABLE taggame
(
  "TagGameID" serial NOT NULL,
  "TagID" integer NOT NULL,
  "GameID" integer NOT NULL,
  "DateAdded" timestamp without time zone NOT NULL,
  "AddedUserID" integer NOT NULL,
  "ModifiedUserID" integer NOT NULL,
  CONSTRAINT taggame_pkey PRIMARY KEY ("TagGameID")
)
```

### note
``` sql
CREATE TABLE note
(
  "NoteID" serial NOT NULL,
  "GameID" integer,
  "Description" text NOT NULL,
  "Public" smallint NOT NULL,
  "DateAdded" timestamp without time zone NOT NULL,
  "DateModified" timestamp without time zone NOT NULL,
  "AddedUserID" integer NOT NULL,
  "ModifiedUserID" integer NOT NULL,
  "TagID" integer,
  "DurationID" integer,
  "PlayerCountID" integer,
  CONSTRAINT note_pkey PRIMARY KEY ("NoteID")
)
```

The rest are either not used or are kind of just prototypes right now:

### comedygroup

### suggestion

### suggestiontype

### suggestiontypegame

### userlevel

### user

### permissionkey

### permissionkeyuserlevel