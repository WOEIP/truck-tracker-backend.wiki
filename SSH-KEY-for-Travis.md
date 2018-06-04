```bash
KEYFILE=""
travis encrypt-file $KEYFILE --add
sed --in-place 's/openssl/echo $SSH_PRIVATE_KEY | base64 --decode | openssl/' .travis.yml 
base64 -i ./travis-ci-truck-tracker-backend.enc | tr -d '\n' | xclip -i -sel clip
# Paste into travis as $SSH_PRIVATE_KEY
