# Support guide

## Before opening an issue

1. Search [existing issues](../../issues) for the symptom and addon name.
2. Note the addon version and client build. Use `/reload` to check whether the problem survives a UI reload.
3. For a suspected conflict, disable other addons temporarily, reload, and retest. Re-enable the suspected addon and repeat the same steps. Record the results and both versions.

## Generate a ForgeFrames diagnostic report

1. Open **Report a Bug** in the ForgeFrames settings footer, or enter `/forgef bug` or `/forgeframes bug`.
2. Select the affected module, describe the issue, and enter the steps to reproduce it. Keep optional addon inventory and error details off unless they help explain the problem.
3. Choose **Generate Report**. Review and edit the Markdown preview. Remove account or character details, chat, local paths, and anything else you do not want made public.
4. Choose **Copy Report** and press **Ctrl+C**. Open the [issue chooser](https://github.com/guardgr01/ForgeSupport/issues/new/choose) in your browser, select the appropriate form, and paste the reviewed diagnostic text into its report field. Submit the issue manually.

GitHub issues and screenshots are public. Crop or redact character names, chat, account information, and unrelated windows in screenshots. Include enough of the interface to show the problem.

## Clean installation of ForgeFrames

1. Back up the current addon folder and its SavedVariables before changing files.
2. Use a ForgeFrames package you obtained from an authorized distribution source. With the game closed, move the previous ForgeFrames folder outside the client's AddOns directory.
3. Extract the package so that `ForgeFrames.toc` is directly inside `Interface/AddOns/ForgeFrames/`. Check for an extra nested folder and enable ForgeFrames in the AddOns list.
4. If you need a factory-settings test, keep the backup and temporarily move only the ForgeFrames SavedVariables files outside the WTF directory with the game closed. Restore them after testing if needed.

ForgeTalents support is planned. This guide describes the existing ForgeFrames workflow.
