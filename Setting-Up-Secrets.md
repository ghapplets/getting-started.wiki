To ensure you GitHub App is secure, we need to store some secrets into K8S.  All of the secrets will need to be stored in `base64` encoding.

## Using a `secrets.yaml` file

- Create a copy of the `secrets.example.yaml` file in the `hubotjs-environment` directory named `secrets.yaml`
- To base64 encode text, run the following command:
  `echo P@ssw0rd | base64`
- To base64 encode a file, run the following command:
  `cat sample-applet.2018-07-09.private-key.pem | base64`
- Run the two commands above for you GitHub App ID, installation ID and the downloaded PEM file you created for your GitHub App. For the installation ID, go to the settings page of you GitHub App installation and  take note of the ID as shown in the URL bar (e.g. ?/settings/installations/XYZ)
- You should copy and paste the results of the command above into the corresponding keys in the secrets.yaml file.
  - `GH_APP_ID`
  - `GH_PEM_KEY`
  - `GH_INST_ID`

## Placing the secrets into K8S

- To upload the keys, run the following command:
  `kubectl create -f secrets.yaml`
- Now in your code you can access the secret values by doing something like this:
  ```
  const appId = parseInt(
    Buffer.from(
      fs.readFileSync("/secrets/default/gh-applets/GH_APP_ID"),
      "base64"
    ).toString("ascii")
  );
  ```

