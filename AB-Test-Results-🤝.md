We will do proper A/B Testing once we officialy go public and have userbase that is large enough for good statistical results. Our main tool will be Google Analytics.

### Things we want to A/B test:
#### User sign up
We will serve different versions by user-agent.
- Users who visit our page with Chrome will be served version A.
- Users who visit our page with any other browser will be served version B.

Version A will have a very intrusive pop up advising users to sign up by warning that their progress will not be saved.
Version B will have a subtle alert showing users a warning that by not signing up any progress will be lost.

We will measure (also metric for success):
- Engagement - which variant resulted in more sign ups
- Average session duration

#### Bigger topics vs smaller topics
Again we will serve different versions by user-agent.
- Users who visit our page with Chrome will be served version A.
- Users who visit our page with any other browser will be server version B.

Version A will have less topics, but the topics will include more challenges.
Version B will have more topics, but the topics will include less challenges.

We will measure (also metric for success):
- Challenges solved - which variant resulted in more challenges solved

## Current method

We have two versions of an element (A and B) and a metric that defines success.
Our metric was simple - which version gives the user a better feeling, a quick decision.

We conducted a manual person by person poll. They just had to choose whether they like A (light theme) or B (dark theme).

The light theme.

![Light Theme](https://i.imgur.com/BCSqFmS.jpg)

The dark theme.

![Dark Theme](https://i.imgur.com/scXSxkY.jpg)

#### Results

- 76% of all users chose variant A (light theme).
- 24% of all users chose variant B (dark theme).

Currently we will stay with the original (light theme), but we will consider adding it as an option in the future.

