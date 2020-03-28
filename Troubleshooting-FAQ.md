## Hey!

_This is a collection of regular issues that users run into when running an Assetto Corsa server, and how to avoid them! I'll try to add to this list when new things come up._

If you have an issue that isn't answered here please pop over to the Support channel on our [Discord](https://discordapp.com/invite/6DGKJzB) server. We'll be happy to help! The best thing you can do is have a look at your server logs and pick out any errors, they're usually quite descriptive and will help us pin down the problem.

#### My drivers can't connect to the server

1. Make sure your ports are forwarded for _both_ UDP and TCP traffic, in both your firewall and router.
2. Are you running modded content? If so make sure that your drivers have the exact same version and configuration of each mod. _This includes multiple layouts, even if you are not using them_, for example if you have a wet layout for a track installed on the server all drivers will need that layout installed too, even if you're not racing on it!
3. Are you running a locked entry list? If so ensure that the driver is in the entry list with the correct GUID.
3. Is the error actually server related? There may be a client crash happening during loading, that could be related to the track, car, other mods (some unstable versions of CSP can cause issues, try moving to the "recommended" version) or some combination of all of these things.

#### I can't log in to the Server Manager web interface

_if hosted with assettocorsaservers.com:_

1. Make sure you aren't using your email address as your username. Each server instance will have a unique login, with specific details sent to you via email (and view-able in your assettocorsaservers.com control panel).
2. Drop us an email, we'll do our best to get you racing in no time!

_if self-hosted:_

You can use the ``admin_password_override`` option inside ``config.yml`` to temporarily override the admin account password if you've forgotten it.

#### I'm struggling to upload mods

1. Are you using chrome? Other browsers _should_ work, but Chrome _definitely_ works, so give it a go if you haven't already.
2. Are you batch uploading loads of mods at once? If so try doing a few at a time instead, or transferring them all through some other means. Unfortunately uploading a large chunk of mods at once can overload the browsers allocated RAM and cause all sorts of issues.

#### I'm updating from some old Server Manager version, what do I need to do?

_For a normal update_ you just need to replace the executable in your old install and update your ``config.yml`` to add any new options that the new version added, just compare the new config.example.yml to your existing config. 

_If you're moving from a single server install to multiserver_ the process is a bit more complex, and unfortunately you will have to reconfigure the server options from scratch. However you can move across old results files by copying the folder over to ``SERVER_00/results/`` and import championships/race weekends by exporting them from the old install and importing to the new through the Server Manager UI.

#### ACTI (https://www.racedepartment.com/downloads/acti-assetto-corsa-telemetry-interface.3948/) isn't working!

Overly long sessions (I'm not sure where the cutoff is, somewhere longer than five hours) can cause ACTI to stop working completely, if ACTI isn't working for you in a session try reducing the length of the session. Generally running really long sessions in AC isn't a great idea anyway, we'd suggest looking into looping sessions instead.

#### Sol is going crazy! The time is going really fast at the start of a session!

Unfortunately we can't fix this, it seems like after a session the time of day reverses back to the start time set for the next weather. If your practice lasts three days (in game time) and you only have one weather configured then at the start of qualifying the time will reverse three days to get back to the weather start time. Alongside this there seems to be a bug where clients will get stuck with the time reversing/advancing quickly for even longer than you would expect. I have no idea what causes this, but it's not really our area. 

My only advice is to make sure your wait times between sessions are long enough to allow Sol/CSP to stabilise the weather, especially if you're using large time multipliers.

#### I'm using an Oculus Rift, when I join my server, I can't see anything!

This is an interesting one. If you're hosting an AC server from your machine and using an Oculus this can happen, you have two options:

1: Switch to using OpenVR in content manager instead of Oculus mode
2: Move your Server Manager .exe out of the root Assetto Corsa folder, having other .exe files next to the assetto corsa .exe confuses the Oculus!

#### The "Open in Simresults" button doesn't work!

You probably need to make the manager "Open" so that Simresults can access the results files without account permissions, you can do this on the Server -> Accounts page.

#### How do I use the "Download Missing Content" button in Content Manager?

For that button to work you need to add the download link for the content on the page for the track/car (go to content -> tracks/cars and setups and then find the specific track/car you want to add the link for) and then add the download link to the Download URL field in the Metadata section. Some download links will work better than others (I know for sure that Mega and similar sites work well), but if the site requires login (like RD) then it's a bit less seamless.

#### I reuploaded some content and added a layout/modified something to do with the content, but it's still showing the old data!

Try clearing your browser cache, Server Manager caches data extensively to help with page load performance. This can affect certain things to do with content such as layouts and pit boxes when uploading updated versions.