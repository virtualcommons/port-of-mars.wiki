## Tournament schedule Fall 2020

- Initial start, Wednesday September 30th at 3pm and 7pm Arizona time
- Subsequent round on Friday (or continuing round 1 depending on participation)
- final tournament champion round will either be Friday or the following week

### Create a new tournament round

```
yarn cli:prod tournament round --tournamentName main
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