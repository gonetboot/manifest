<p>
  <a href="https://github.com/gonetboot/netboot">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gonetboot/netboot/develop/.github/readme-banner-dark.svg">
      <img alt="Netboot" src="https://raw.githubusercontent.com/gonetboot/netboot/develop/.github/readme-banner-light.svg" width="267">
    </picture>
  </a>
</p>

# The systems that Netboot can install

[`v1/catalogue.yaml`](v1/catalogue.yaml) has every system that
[Netboot](https://github.com/gonetboot/netboot) can get: in which versions, for which processors,
where its files are published, and how it is installed.

Every Netboot comes with a copy. “Check for new systems” on its Media page gets the newest one from
here, and what is new in it can be installed at once, without a new Netboot.

## Adding a version or a system

1. Change `v1/catalogue.yaml`. Its first lines say what each word means.
2. Set `updated` to the day. No server goes back to a list that is older than the one that it has.
3. Open a pull request. Netboot reads the list then, as a server would, and asks the mirrors for
   everything that it names.

Every server can have it as soon as that is merged. GitHub may take five minutes to hand it out.

A new version of a system mostly takes nothing but its addresses here. So does a system that is
installed like one that is here already, with an answer file that Netboot has. One with an
installer of another kind takes a new Netboot first.

To try a list before that, put it into the data folder of a server as `manifest.yaml`, and start
that again.

## What must not change

Every Netboot that was ever released goes on to read this list:

* It stays at `v1/catalogue.yaml` on the default branch, because that address is built in.
* No word gets another meaning than it had. A new word is passed over by a Netboot that does not know
  it. Where that would do harm, say with `needs` which Netboot it takes, and older ones leave
  that release out.
