https://developers.dhis2.org/docs/guides/publish-apphub/

To publish the app release to DHIS2, follow these steps:
### Prepare a release
1. On the main branch, run `yarn version --patch`
2. Run `git push origin main --follow-tags`

### Create a release
1. Navigate to the app repository on GitHub and Click Releases on the Section on the right.
2. Click draft a new release. Use the tag-version that was created in the previous step (eg v1.0.2). Optionally type in a release title and description and click Publish release.

The GitHub action should be triggered and after a couple of minutes your new version should be pushed to the App Hub! 🎉

You can check the Action status and logs by clicking the Actions-tab in GitHub.