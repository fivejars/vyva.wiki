## Vimeo application

1. Go to https://developer.vimeo.com/apps and sign in with your main Vimeo user account.
2. In the top right corner click on the "+ Create an app" button
3. Input the application name and the description (e.g., "Video Automation")
4. Generate an access token
    1. Go to the Authentication section > Generate an access token
    2. Select "Authenticated (you)"
    3. Select the following permissions:
        - Private
        - Edit
        - Upload
        - Video Files
    4. Hit "Generate"
5. Under "Personal Access Tokens" you should see a new token authenticated to "_your account name_".

## Vimeo CLI
6. Log into your conversion tool server, edit `/home/vyva/vimeo-cli/config.xml`:
   1. copy `Client Identifier` to `vimeo.client_id`
   2. copy `Client Secret` to `vimeo.client_secret`
   3. copy `Token Number` to `vimeo.access_token`

## Virtual YMCA website.
7. Go to your Virtual YMCA website, login as an administrator.
8. Go to Admin menu > Virtual YMCA settings > Video Automation.
9. Fill out the Vimeo Settings section and submit the form so save changes.
