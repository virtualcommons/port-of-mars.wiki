### Create a new database migration

If the schema changes (i.e., add attributes or relationships to typeorm entities in `server/src/entity`) we need to create and apply typeorm data migrations.

In the server container:

1. `% yarn typeorm migration:generate -n NameOfTheChange`
2. `% yarn typeorm migration:run`

Commit the entity changes and generated migration together.

### Modify settings

1. Edit settings in `keys/settings.json` 
2. Run `yarn cli settings reload` in the server container e.g., `docker-compose exec server yarn cli settings reload`

### Data analysis and export

Entry point is currently [exportData](https://github.com/virtualcommons/port-of-mars/blob/a43e95fd827f6e344cd6aa02c3e2dd29d8dec208/server/src/cli.ts#L42) in https://github.com/virtualcommons/port-of-mars/blob/main/server/src/cli.ts

The general flow is to query all game events and players given the constraints (list of ids, min / from date) and then run a series of Summarizers over them.

The entire Mars Event deck is serialized by the TakenStateSnapshot that captures the entire state of the game at the beginning of the game. Currently TakenStateSnapshot only runs at the beginning of the game.

The Summarizers iterate over the querysets and generate CSVs based on the data within, usually by applying game events, in order, to a fresh GameState and then serializing the results.

`GameEventSummarizer` emits a CSV where each line has the serialized game event, the game state before the event was applied, the game state after the event was applied, and the role that generated the event. NOTE: to support flexible group sizes this will need to be changed to a player ID, with a server ID sentinel value indicating that the server generated the event.

`AccomplishmentSummarizer` emits the static set of Accomplishments (in-code / in-memory) at the time of data export as a CSV. This may need to be versioned and/or moved into the DB to support differing sets of Accomplishments across different runs of the Port of Mars https://github.com/virtualcommons/port-of-mars/issues/719

#### R analysis workflow

The post-processing data workflow developed by @cpritcha runs a series of R functions over the raw CSVs in `/dump`. The entry point is https://github.com/virtualcommons/port-of-mars/blob/a43e95fd827f6e344cd6aa02c3e2dd29d8dec208/analytics/R/export.R

This step generates intermediate mostly long form data. 

Once the entire tournament has been run and we want to aggregate data and combine it with the survey data (currently from Qualtrics) we need to convert it into wide form and manipulate its structure. This code is in https://github.com/virtualcommons/port-of-mars-analysis

Entry point is `main.R`

TODO: tournament_dir should probably be a parameter, max_game_rounds should be part of the GameMetadata https://github.com/virtualcommons/port-of-mars/issues/721

`GameMetadata` should be read in from some kind of summary file and then incorporated into game.R `game_metadata_expand` which produces the "codebook" describing the data columns and what they mean.

IMPORTANT: The `survey_cultural_renames`, `survey_round_begin_renames`, `survey_round_end_renames` data structures in https://github.com/virtualcommons/port-of-mars-analysis/blob/c48147011d3854d75e12e8b8d9947faf2e32e912/R/survey.R#L14 will need to be updated when the Qualtrics survey changes (any new questions, reordered questions, etc)

















