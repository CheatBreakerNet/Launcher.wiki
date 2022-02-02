32-bit Java installations on Windows could set your minimum RAM allocation to `512MB` while CB requires it to be set to `1024MB`

**Follow this guide to change your minimum Java RAM allocation:**

1. From the Desktop, right-click `This PC` and click on `Properties`
2. Click on the `Advanced System Settings` link in the left column
3. In the `System Properties` window click on the `Environment Variables` button
4. Find the `_JAVA_OPTIONS` variable
5. Search for `512` in its field and replace it with `1024`
6. Save and start CB