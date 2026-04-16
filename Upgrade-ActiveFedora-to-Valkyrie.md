# Choosing a Valkyrie-compatible Storage Solution

Currently, the Hyrax community supports Postgres, Fedora 4 and Fedora 6 as Valkyrie-compatible storage solutions. Valkyrie is designed to work with other solutions, but the community has not tried them yet. If you are using Valkyrie with another storage solution, we'd love to hear about it!

Choosing a storage solution will depend on your local needs and goals. Adopters have chosen storage solutions based on response time, institutional expertise and other factors.

Hyrax has [three test environments](https://github.com/samvera/hyrax/wiki/Run-Hyrax-Development-Environment-In-A-Container) which can be run in Docker:
* Fedora 4: Dassie
* Fedora 6: Sirenia
* Postgres: Koppie

The Samvera Community runs three test instances of Hyrax for the public to try:
* Fedora 4: https://dev.nurax.samvera.org
* Fedora 6: https://f6.nurax.samvera.org
* Postgres: https://pg.nurax.samvera.org



# Migration Methods

## Postgres

### Freyja
Freyja is the built-in migration adapter included in Hyrax 5.x. Freyja performs a "lazy migration" in which works and files are migrated to Postgres as they are accessed by users. Rob Kaufman gave a [presentation on Freyja at Samvera Connect 2023](https://docs.google.com/presentation/d/1PvM6-sKf72zE6KKtmhD0Cith-Ywxdrpx/edit?usp=sharing&ouid=106564771848082477814&rtpof=true&sd=true).

### Bulkrax
[Bulkrax](https://github.com/samvera/bulkrax) is a bulk import and export tool used for Samvera software. Bulkrax enables migration of multiple files at once.

## Fedora 6

### Frigg
Frigg is the built-in migration adapter included in Hyrax 5.x, which is currently under construction. Frigg performs a "lazy migration" in which works and files are migrated to Fedora 6 as they are accessed by users. Rob Kaufman gave a [presentation on Frigg at Samvera Connect 2023](https://docs.google.com/presentation/d/1PvM6-sKf72zE6KKtmhD0Cith-Ywxdrpx/edit?usp=sharing&ouid=106564771848082477814&rtpof=true&sd=true).

### Bulkrax
[Bulkrax](https://github.com/samvera/bulkrax) is a bulk import and export tool used for Samvera software. Bulkrax enables migration of multiple files at once.


# FAQ

Q: Where can I get help?

A: The #hyrax channel in the Samvera Slack is a great place to ask questions. For Fedora-specific topics, try the #fcrepo channel. Also, consider joining the [weekly Tech Call](https://samvera.atlassian.net/wiki/spaces/samvera/pages/405211059/Notes+from+Tech+Meetings+and+Calls). Many folks who have worked on Hyrax migrations and Samvera Tech leadership regularly attend the call.


Q: Can I stay on ActiveFedora and still use Hyrax 5.x?

A: Several adopters have chosen to use ActiveFedora with Hyrax 5.x and experienced good results. Be aware that the community does plan to deprecate ActiveFedora in a near future release, so we do not recommend staying on ActiveFedora permanently. 