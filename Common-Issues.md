### "PVP is not permitted in this region" message
This message may display when attempting to use an ability. This is because the WorldGuard region where the ability is being used does not allow pvp, or combat; therefore, abilities are not permitted either. Follow the instructions below in accordance to your WorldGuard version (Use `/ver WorldGuard` to see which version you are using if unsure) to solve this problem.

#### WorldGuard 7
1. Ensure you are in the region where the message is displayed when attempting to use an ability
2. Execute the command `/region flags`, which will display a list of flags that can be toggled
3. Locate the `pvp` flag, which should be on the first page
4. Click `Allow` by opening your chat and clicking on the text, the color of the text should change to white if successful

#### WorldGuard 6
1. Identify the name of region where the message is displayed when attempting to use an ability
2. Execute the command `/region flag <region name> pvp allow`, which should send a yellow confirmation message if successful

After following the above steps for the respective WorldGuard version, abilities should be usable. Additionally, the `Allow` can be swapped for `Deny` to deny ability usage in a certain region (for example, a spawn).