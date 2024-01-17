## Waydroid

Our initial idea for getting Android apps to work on SailfishOS was an
application called \"Waydroid\". This app is often referred to in other
similar projects.

Waydroid is an open-source project that aims to bring compatibility for
Android applications on Linux-based systems. It provides a solution for
running Android applications in containers on a Linux distribution,
allowing users to use Android apps without the need for an emulator.

Technical aspects of Waydroid:

- Containerization: Waydroid utilizes containerization technology to
  create an isolated environment for running Android. Containers
  provide a lightweight and efficient way to package and run
  applications along with their dependencies.

- Wayland Integration: Waydroid leverages the Wayland display server
  protocol for graphical rendering. Wayland is a display server
  protocol used in many Linux systems as an alternative to the more
  traditional X Window System (X11).

- Binder Nodes: Android uses a mechanism called Binder for
  Inter-Process Communication (IPC) between different components.
  Waydroid implements Binder support to facilitate communication
  between the Android container and the Linux host system.

### Issues with Waydroid

The issue with Waydroid we ran into is that it needs access to certain
Binder Nodes in the Android BinderFS[^1]. If you're unfamiliar with the
BinderFS, contains a summary and additional information on Binder Nodes
(in Dutch). Generally, all that needs to be done is setting the
appropriate kernel configuration flags to enable binder nodes and
setting the right values in a configuration file(See [this readme](https://github.com/sailfishos-open/waydroid/blob/777a4429c49b915f69a682effd7963c9dc145c1a/README.md)). We tried both of
these things, but when running `waydroid init`, it still couldn't find
the binder nodes. We didn't manage to figure out why this error occurs.
Details can be found in chapter [The Waydroid Error](#the-waydroid-error).

To solve the issue, we tried several different methods. These methods
are further explained below.

### Installing with Chum repo.

By far the easiest way to install Waydroid is by using the The Chum
repository provides a collection of applications, tools and libraries
compiled for various hardware architectures and Sailfish OS release
versions. Their ambition is to become the principal software
distribution platform for Sailfish OS.

By using the [chum gui application](https://github.com/sailfishos-chum/sailfishos-chum-gui#readme), which can be installed with the [chum gui installer](https://github.com/sailfishos-chum/sailfishos-chum-gui-installer#readme). With the gui installer
you can easily search for Waydroid and its dependencies and
automatically install the correct packages.

Unfortunately, after installing both Waydroid and the binder-nodes
package for Waydroid, it doesn't run. Initializing Waydroid with
`waydroid init` in the command-line raises an error. Additional
documentation on this error is documented in chapter [The Waydroid Error](#the-waydroid-error).
In addition, tapping the Waydroid icon in the apps tray launches Waydroid, but the app displays
the Waydroid session is stopped. There is a button which displays 'Start
Session', but after tapping `start session` it nothing happens. We think
this might be because `waydroid init` never successfully ran.

### Installing manually

Installing Waydroid manually can be done by following this [guide](https://github.com/lal883/tama-sailfish-waydroid-instructios/blob/main/README.md). The guide was
made for a Sony Xperia, but according to our research it should, work
for any other phone with the same Sailfish OS version too. However, due
to several reasons, we could not successfully install Waydroid using
this guide.

The main issue was that the main dependency `python3-gobject` wasn't
available anywhere. As a result, we couldn't build Waydroid.

### Installing with the build of Sailfish OS.

We then tried installing Waydroid during the SailfishOS build on the
build server. The SDK has a tool called `mb2`, which is a wrapper around [rpmbuild](https://linux.die.net/man/8/rpmbuild)
. This tool is used in the packaging process for the SailfishOS build on
the build server. We tried adding Waydroid as a package in the pattern
files[^2]. Unfortunately, this didn't solve the problem either. We tried
building it manually with mb2. This too, didn't work. Both methods
either raised dependency errors, or didn't show up after installation.

### What could be the issue?

The problem most likely has something to do with the binder-nodes. These
get built along with the rest of the operating system, but for an
unknown reason Waydroid can't find them. When continuing this project,
this would be a good place to start.

## The Waydroid Error

When running the command `waydroid init`, the error in table [1](#fig:binder_node_error) occurred. Running `waydroid log` showed the exact same error, with no further issues. This error is the main reason we couldn't get Waydroid to work; it wouldn't detect our
binder nodes, despite the required binder nodes being present in `/dev`.

<figure id="fig:binder_node_error">
<div class="sourceCode" id="cb1" data-firstline="1" data-linenos=""
data-breaklines=""><pre class="sourceCode bash"><code class="sourceCode bash"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a><span class="ex">[root@FP4</span> defaultuser]# waydroid init</span>
<span id="cb1-2"><a href="#cb1-2" aria-hidden="true" tabindex="-1"></a><span class="ex">[13:39:49]</span> ERROR: Binder node <span class="st">&quot;binder&quot;</span> for waydroid not found</span>
<span id="cb1-3"><a href="#cb1-3" aria-hidden="true" tabindex="-1"></a><span class="ex">[13:39:49]</span> See also: <span class="op">&lt;</span>https://github.com/waydroid<span class="op">&gt;</span></span>
<span id="cb1-4"><a href="#cb1-4" aria-hidden="true" tabindex="-1"></a><span class="ex">Run</span> <span class="st">&#39;waydroid log&#39;</span> for details.</span></code></pre></div>
<figcaption>Waydroid init - binder node error</figcaption>
</figure>

According to multiple sources(add sources), all we had to do was compile the kernel with the flags below.

<figure id="fig:binder_node_kernel_config">
<div class="sourceCode" id="cb1" data-firstline="1" data-linenos=""
data-breaklines=""><pre class="sourceCode bash"><code class="sourceCode bash"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a><span class="co"># File: $ANDROID_ROOT/kernel/fairphone/sm7225/arch/arm64/configs/lineage_FP4_defconfig</span></span>
<span id="cb1-2"><a href="#cb1-2" aria-hidden="true" tabindex="-1"></a><span class="va">CONFIG_ANDROID_BINDER_IPC</span><span class="op">=</span>y</span>
<span id="cb1-3"><a href="#cb1-3" aria-hidden="true" tabindex="-1"></a><span class="va">CONFIG_ANDROID_BINDERFS</span><span class="op">=</span>y</span>
<span id="cb1-4"><a href="#cb1-4" aria-hidden="true" tabindex="-1"></a><span class="va">CONFIG_ANDROID_BINDER_DEVICES</span><span class="op">=</span><span class="st">&quot;binder,hwbinder,vndbinder&quot;</span></span></code></pre></div>
<figcaption>Kernel Config - binder node definitions</figcaption>
</figure>

We posted a question [on the sailfish forums](https://forum.sailfishos.org/t/the-fairphone-4-thread/17543/2?u=dimac4455). The answers gave us some ideas, but none worked.
We haven't asked any questions in the IRC chat yet, as we were still
checking the logs for other ideas. However, we ran out of time.

[^1]: To read more about the Android BinderFS, I recommend [this blogpost](https://brauner.io/2019/01/09/android-binderfs.html).
[^2]:
    Pattern files are a kind of build recipe for the build image. For
    more information, read [chapter 8.3 in the SFOS porters guide](https://docs.sailfishos.org/Develop/HADK/SailfishOS-HardwareAdaptationDevelopmentKit-4.5.0.19.pdf).
