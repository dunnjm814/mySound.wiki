## Login
As an unauthorized user, I want to be able to log in to the site with a form so I may access my information.
### Questions
* Username or email?
  * User can use either username or email to login 
* What routes?
  * login via `/login` route
* Where will user be redirected?
  * User will be redirected to `/` homepage
* OAuth for sign-in?
  * maybe?
* Invalid credentials?
  * display appropriate error messages.

### Acceptance Criteria
1. Given that I'm a logged out user
   * When I'm at `/login` route
   * There will be a button that displays react modal to log me in
2. When I try to fill out the form with invalid credentials
   * I see error messages that notify me of my mistake
3. When I supply successful login credentials
   * I will be redirected to `/` homepage route

## Signup
As an unauthorized user I want to be able to sign up for the site via a signup form. 
### Questions
* Username and email to signup?
* Password confirmation?
* What signup routes?
* Redirect after signup?
* OAuth?
* Username already exists?
* Incorrect password confirmation?

### Acceptance Criteria
1. Given I'm a user who has not signed up,
   * I'm on `/signup` route
   * Signup form modal with email, username, and password fields accompanying a "Sign Up" button
2. When I attempt to sign up with email or username that already exists
   * Message stating user or email already exists
3. When I fill the form with valid credentials and press "sign up"
   * I will be redirected to homepage `/` route
4. When I'm a user who just signed up
   * I refresh the homepage at `/` route I will still be logged in

## User tracks
As a user I want to be able to see tracks that I've made on my page.
### Questions
* Where do I upload my tracks?
* Where do I see tracks I've uploaded? 
* Where do I click to take me to see my tracks?

## Track edit
As a user I want to be able to edit aspects of description for an uploaded track.
### Questions
* How do I edit a track description?
* How do I edit a track title?
* How can I add decorative images to my track?
* How can I replace the audio clip entirely?
* How can I change whether other users can add my track to a remix list?

## Delete Track
As a user I want to be able to remove tracks from the site
### Questions
* How do I delete a track?

## Media bar
As a user I expect to see a media play bar below tracks uploaded to the site
### Questions
* Can I change what part of the track is being played with the media bar?
* Does the media bar accurately display where in the track I am listening?
* Can I start and stop listening to a track from the media bar?

## Feedback
As a user I want to give and receive feedback on tracks uploaded to the site.
### Questions
* Can I leave feedback on a track?
* Will my profile icon be displayed on the section of track where my feedback was left?
* Can I remove feedback from a track?

## User Pages
As a user I would like a page dedicated to myself where I can save info and see my listed tracks.
### Questions
* How do I access my page?
* How can I change details about myself on the page?
* How do I add/replace my profile picture?
* How can I change my page banner image?
* Inbox for messages from other users at some point?

### Acceptance Criteria
1. As an authorized user, after I log in 

## Waveform
As a user It would be fun to see waveforms representing the track that is currently playing.

## Remix
As a user I would like to be able to select tracks from other artists who have given permission to place into a remix list.

## Likes
As a user I would enjoy being able to 'like' tracks or clips other artists have posted to the site.