Sometimes, things crash, and we have no idea why. SimpleReport is a system that depends on several external pieces of infrastructure, and any one of them can run into issues.

Consider this document a "Choose Your Own Adventure" guide to navigating an incident. If you run into a situation that isn't covered here, congratulations! You're going to have an amazing story to tell. Once you've recovered from the ordeal, make sure you add your knowledge to this document. Even the smallest of contributions will help others as we move forward.

Let's get started, shall we?

# START HERE: Is it Azure?

Remember: SimpleReport depends on Microsoft Azure. If Azure is having trouble with its data center network, whether due to a physical problem at a DC, or due to a networking trunk issue, the critical components that make up SimpleReport may go offline. When these outages are at their worst, the Azure portal may also become inaccessible.

**What to Check**

Your first stop will be to check the [Azure Status](https://azure.status.microsoft/en-us/status) page. This _should_ give you a detailed picture of what condition Azure's services are in.

Unfortunately...Microsoft is notorious for not updating this status page until after an incident has already been resolved...or, in the case of a very bad incident, they won't update until they get enough pressure on Twitter. They may also not be able to update the page at all if any of its dependencies are hosted on their ailing cloud.

To get a better idea of Azure's condition, check out [DownDetector](https://downdetector.com/status/windows-azure/). This status is crowdsourced, and it can usually tell you that Microsoft is having a problem before Microsoft knows about it.

**How to Respond**

_If Azure is the problem_:
* Turn on [[Maintenance Mode]].
* Monitor. There's nothing more you can do until Azure comes back up.

_If Azure is NOT the problem_: Proceed to the next section.

# Check our Subscriptions
If Azure is working, we need to run a sanity check to make sure our Azure subscription is properly allocated.

**What to Check**

Fetch a fresh SU password from the CDC network. Once you have that, log into Azure with your credentials.

What you do next depends on what results from your login.

**How to Respond**

_If you're not able to log in_: 
* Escalate the PagerDuty alert to your backup. You will need someone else to handle on-call until your permissions are rectified.

_If you're not able to log in, and you ARE the backup_:
* See [this section](#politely-panic).

_If you're able to log in, and cannot see any of our subscriptions_:
* Escalate the PagerDuty alert to your backup. You will need someone else to handle on-call until your permissions are rectified.

_If you're able to log in, you cannot see any of our subscriptions, and you ARE the backup_:
* See [this section](#politely-panic).

_If none of the above_:
* Proceed to the next section.

# Check the Backend App Service
The backend consists of our SimpleReport App Service and PostgreSQL Flexible Server instance. Logs from the former should indicate problems with the latter, and will provide you with helpful debugging information.

**What to Check**

Follow the steps in our [Container Debugging](https://github.com/CDCgov/prime-simplereport/wiki/Container-Debugging) document.

**How to Respond**

_If the error messages indicate a problem acquiring a database changelog lock_:
* Follow the steps [here](https://github.com/CDCgov/prime-simplereport/wiki/Releasing-Changelog-Locks).

_If the error messages indicate a problem with application startup, and the problem is the DATABASE_:
* See [this section](#check-the-database).

_If the error messages indicate a problem with Okta_:
* See [this section](#check-okta).

_If the error messages indicate a problem with ANYTHING ELSE_:
* Perform a [slot swap](https://github.com/CDCgov/prime-simplereport/wiki/Swapping-Slots).

_If swapping slots doesn't solve the problem_:
* See [this section](#check-akamai).

_If none of the above work_:
* See [this section](#politely-panic).

# Check the Database
Without our database running the show, SimpleReport will grind to a halt. This is arguably our most critical component outside of the code itself.

**What to Check**

First, make sure the database isn't in a maintenance window. Full documentation for the managed maintenance, and how to find out when it is scheduled, can be found in [Microsoft's documentation](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/how-to-maintenance-portal).

Next, check the basics. Does the database exist? Is the server started and running? Perform your standard sanity checks. If you need detailed instructions for troubleshooting, including diagnosing metrics that are outside of expected ranges, [start here](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/how-to-high-cpu-utilization?tabs=postgres-13).

**How to Respond**

_If the database is in a maintenance window_:
* Monitor. There's nothing more you can do until maintenance is finished. Maintenance should be happening on a weekend outside of business hours, and usually lasts no more than an hour, so you won't need to worry about maintenance mode for this.

_If the maintenance window lasts until the start of business hours_:
* Call DevSecOps, and make some popcorn. There will be some fun calls with Microsoft Support you can listen to in your near future.

_If the database is turned off_:
* Turn it on by clicking the "Start" button.

_If the database is started, but isn't responding_:
* [Restart](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/how-to-restart-server-portal) the database.

_If the restart doesn't fix the issue_:
* Attempt to connect to the database using the [Bastion procedure](https://github.com/cdcent/simplereport_docs/blob/main/azure/query-db.md). More information about that is included in our secure docset, which can only be accessed with a CDC account and if you are a part of the CDCent org.

_If you are unable to Bastion into the database_:
* See [this section](#politely-panic).

_If the database doesn't exist_:
* Did you make a typo in the search box? Are you in the right subscription?

_If you're sure you typed it correctly, and you verified that you're in the right subscription_:
* See [this section](#politely-panic).

# Check Akamai
Ah, Akamai: wonderful purveyor of rapid data and blocker of unwanted DDoS attacks when it works, and an endless source of confusion and misery when it doesn't.

Akamai is our Content Delivery Network (CDN) layer. It is controlled through a CDC-owned panel, with a dedicated support team.

**What to Check**

First, make sure the backend is working. You'll want to follow the steps in [Check the Backend](#check-the-backend) above to verify that.

If the backend is up, try to navigate to the website again. If you see this screen:

![image](https://user-images.githubusercontent.com/93527746/221997083-1e8227bf-94f2-4e71-9496-7fc81761c7ec.png)

...your problem is likely Akamai. The screen above is what renders when Akamai logs an error while trying to load the origin site. To confirm, navigate to the following URL, replacing `<env>` with your environment's shortcode:

```
https://origin-<env>.simplereport.gov
```

What you do next will depend on what you see at the link above. Specifically, make sure that you aren't seeing a certificate error of any sort.

**How to Respond**

_If you see the Akamai error screen, and the origin link loads with no certificate error_:
* Call DevSecOps. Make it their problem...you'll thank me later. (Editor's Note: This statement was written by a DevSecOps engineer.)

_If you see the Akamai error screen, and the origin link loads WITH A CERTIFICATE ERROR_:
* Call DevSecOps. They forgot to renew an SSL certificate, or Azure somehow lost it. Regardless, it's _their_ problem, now.

_If you see the Akamai error screen, and the origin link DOES NOT LOAD_:
* See [this section](#politely-panic).


# Check Okta
We use Okta as our central clearinghouse for authentication and authorization throughout the app. If Okta goes down, we're dead in the water.

**What to Check**

To see if Okta is reporting an outage, you can check [their status page](https://status.okta.com/). They tend to be pretty good about providing updates, and will likely send notifications via email, as well.

You can also leverage [DownDetector](https://downdetector.com/status/okta/) as an early-warning system for potential issues.

**How to Respond**

_If Okta reports an outage_:
* Turn on [[Maintenance Mode]].
* Monitor. There's nothing more you can do until Okta comes back up.

_If Okta is up, but authorization and authentication are still broken_:
* Call DevSecOps. There is likely a configuration issue that needs to be taken care of, or Terraform decided to nuke something. Regardless, it's time to make this their problem.

<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />

# Politely Panic
If you've reached this part of the document...now you can start to panic. But, let's panic constructively! 

If you have a secondary on-call member, escalate your alert to them.

If you _are_ the secondary, or have no secondary to escalate to, now is the time to escalate the alert to the entirety of the on-call list. Make direct phone calls if you have to; our goal is to get as many eyes on the problem as possible.

If you hit this step, please remember one thing: **breathe**. You've done all you can; this is why we are a team. We're all here to help, and we will get through this!