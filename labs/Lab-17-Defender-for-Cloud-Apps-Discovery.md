# Lab 17 - Discover and restrict cloud apps with Defender for Cloud Apps

**Time:** about 15 minutes · **Licence:** Microsoft Defender for Cloud Apps (included in Microsoft 365 E5) · **Role:** Security Administrator or Cloud App Security Administrator

## Scenario

Staff use cloud storage services nobody approved. Use Defender for Cloud Apps to look up an app's risk score, mark it **sanctioned** or **unsanctioned**, and understand what actually blocks it.

## Exercise 1 - Look up an app

1. Sign in to the **Microsoft Defender portal** (`https://security.microsoft.com`).
2. Go to **Cloud apps > Cloud app catalog**.
3. Filter **Category** = **Cloud storage**, and select **Dropbox**.
4. Look at the **risk score** and the **General**, **Security**, **Compliance** and **Legal** tabs. The score is built from these factors.

## Exercise 2 - Sanction and unsanction

1. In the Dropbox row (or its details pane), open the **...** menu and select **Sanctioned**.
2. Now select **Unsanctioned** instead and confirm. The tag changes.
3. Apps can also be tagged **Monitored**, which, with Defender for Endpoint, shows users a warning they can bypass.

## Exercise 3 - What makes it block

To actually block an unsanctioned app on users' devices:

1. Devices must be onboarded to Defender for Endpoint, with Microsoft Defender Antivirus real-time protection, cloud-delivered protection, and **network protection in block mode**.
2. In the Defender portal go to **Settings > Cloud Apps**, and under **Cloud Discovery** select **Microsoft Defender for Endpoint**, then tick **Enforce app access**.
3. In **Settings > Endpoints > Advanced features**, turn on **Custom network indicators**.
4. Tag the app **Unsanctioned** again. With blocking enabled, a **Tag as unsanctioned?** dialog appears: select **Save** to block on all devices, or pick a scoped profile to limit it to some device groups.
5. From then on, an onboarded device that browses to Dropbox gets a block page. This works in InPrivate windows and other browsers too, because it's enforced on the device.

If you don't have onboarded devices, skip this exercise. Without it, the tag on its own doesn't block anyone.

## Check it worked

On an onboarded Windows device, browse to `https://www.dropbox.com`. You get a block notification, but **allow up to 3 hours** for the block to reach devices (about 30 minutes for **Enforce app access** to switch on, then up to an hour to sync to Defender for Endpoint and up to two more for devices). On a device that isn't onboarded, it still opens.

## Clean up

Remove the **Unsanctioned** tag from Dropbox (choose **Clear tag**, or set it back) so it doesn't affect anyone.

## Gotchas

- Changing tags or scopes can take up to 2 hours to reach devices.
- **Cloud discovery** needs a data source: Defender for Endpoint, a firewall/proxy log upload, or a log collector. A brand-new tenant has nothing to show.
- To block an app for everyone **without** Defender for Endpoint, export the block script (**Cloud discovery > Actions > Generate block script**) for your firewall.

## Sources

- [Govern discovered apps using Microsoft Defender for Endpoint](https://learn.microsoft.com/defender-cloud-apps/mde-govern)
- [View discovered apps on the Cloud discovery dashboard](https://learn.microsoft.com/defender-cloud-apps/discovered-apps)
- [Cloud discovery policies](https://learn.microsoft.com/defender-cloud-apps/policies-cloud-discovery)
