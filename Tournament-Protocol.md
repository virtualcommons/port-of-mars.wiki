## Mars Madness Fall 2020

### 1st Round

- Tuesday, 10/20 at 3:00pm PST
- Tuesday, 10/20 at 7:00pm PST
- Wednesday, 10/21 at 3:00pm PST
- Wednesday, 10/21 at 7:00pm PST
- Thursday, 10/22 at 3:00pm PST
- Thursday, 10/22 at 7:00pm PST

### 2nd Round

- Tuesday, 10/27 at 1500 PST

### 3rd Round (final)

- Thursday, 10/29 at 1900 PST

### Initialization
- create new tournament and deactivate existing tournaments
- create new tournament round with intro + exit survey URLs and appropriate number of game rounds
- create new tournament round dates
- create tournament round invites with hasParticipated=True for all prior participants in the earlier Pilot Test to prevent them from participating in this current round.

## Pilot Test Tournament Fall 2020

- Initial start, Wednesday September 30th at 3pm and 7pm Arizona time
- Subsequent round on Friday (or continuing round 1 depending on participation)
- final tournament champion round will either be Friday or the following week

## Transition to a new round 

1. backup db via `yarn backupdb`
2. create new tournament round with appropriate intro and exit survey URLs and numberOfGameRounds as needed (see below)
3. identify user ids to create invitations for the new tournament round
4. invite users to tournament round
5. export emails
6. create new scheduled TournamentRoundDate 
7. send emails to all newly invited users

## yarn cli commands
### Create a new tournament round

```
yarn cli:prod tournament round create --tournamentId <pk> --introSurveyUrl=https://asu.qualtrics.etc --numberOfGameRounds=11
```

### Create a set of invites for users

```
yarn cli:prod tournament round invite --tournamentRoundId 6 --usersIds 10 11 12 13 14 15
```

### Export emails of invitees for a tournament round

```
yarn cli:prod tournament round emails --tournamentRoundId 6
```

This creates an `emails.txt` csv file to use for creating an email to send out.

### create new scheduled tournament round date

```
% yarn cli:prod tournament round date --tournamentRoundId 6 --date "2020-10-02T15:00:00-07:00"
```

Creates a new scheduled TournamentRoundDate for round ID 6 at October 2, 2020 at 3PM local Arizona time.

### change the maximum number of connections

Edit `server/deploy/settings.template.json` (if you want to make a permanent change for version control) and just change `keys/settings.json`

Then exec into the server container and run

```
% yarn cli:prod settings reload
```

to save your new settings