# Developing Locally on an M1 Mac

1. Downloaded docker-dhis2 (https://github.com/baosystems/docker-dhis2/)
2. Run `docker compose pull`
3. Run `docker compose up --detach`
4. Confirm localhost:8080 is running, login as admin/district
5. Update CORS in system settings > access settings to allow http://localhost:3000/ (https://developers.dhis2.org/docs/guides/debug-instance/)
6. Download dhis2-crosscut-app
7. Run `yarn`  (if not installed, then first run `npm install --global yarn`)
8. Run `yarn install`
9. Run `yarn start`
10. Confirm localhost:3000 is up and running, server is http://localhost:8080/ and username/password is admin/district
11. Login to Crosscut staging