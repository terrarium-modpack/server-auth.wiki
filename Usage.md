1. Install the mod to your game instance
2. Get your dashed premium account UUID. You can do this via [namemc](https://namemc.com).
3. Add your UUID as a JVM property. The argument will look like this: `-Duuid=069a79f4-44e9-4726-a5be-fca90e38aaf5` (if you were Notch).
4. Connect to a server using this mod.
5. Copy the file which will be called `config/server-auth/keys/public/<your uuid without dashes>`. This would be 069a79f444e94726a5befca90e38aaf5.pub if you were Notch.
6. Send that public key to someone with file and console access to the server.
7. The person with console access will add it to the public key and reload the keys