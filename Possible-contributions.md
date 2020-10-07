# Possible Contributions

The purpose of this wiki page is to suggest potential topics for people willing
to contribute to srsLTE and wish to receive some guidance on possible areas of interest.

This list is not comprehensive and, of course, we are always willing to accept
contributions that are not even mentioned here.

The reason for creating a wiki page here rather than using the ticket feature
directly is mainly to allow tickets to be used for issues srsLTE users encounter.


## Repositories:

The main srsLTE repository is hosted [here](https://github.com/srsLTE/srsLTE).
Typically all pull-requests shall be made against the **master** branch of that repository.

In the month of a new public release (April and October), we will push an additional branch
to the public repo called **next**. 
In order to simplify the integration, we encourage people to submit pull-requests against
this branch, that soon will become the next official srsLTE release.

The [srsLTE documentation](https://docs.srslte.com/) is hosted [here](https://github.com/srsLTE/srsLTE_docs).
All contributions shall be made against the **master** branch here.


## Documentation contributions:

We are happy to review all kinds of addtions/corrections/clarifications/simplifications/extentions to
all of the documention. We are also happy to include new application notes on topics that are currently
not covered.

Potential topics of interest are:

* Usage of srsLTE in combination with other open-soruce projects/components, [like open5gs](https://github.com/open5gs/open5gs) for example.
* Documentation of more complex deployment scenarios, including VoLTE configuration for example.


## Code contributions:

There are a couple of nice-to-have features for srsLTE that are on our todo list but with fairly low priority at the moment.
Therefore it would be great to receive help on those. The list below does not include a full problem description with
specific tasks. Please get in touch with us if you want to received further information on a specific topic.

Perhaps even more welcome than new features are bug-fixes in our existing code base. Static code analyis
tools like LGTM and Coverity provide very good indication for potential issues.


### Feature and performance enhancements:

* Refactor MAC PCAP writing in low-priority background thread
* Radio HW simulator for ZMQ to simulate impairments such as SFO, CFO, amplifier non-linearities, etc.


### General bug-fixing:

* Fix outstanding code issue identified by:
    * LGTM (https://lgtm.com/projects/g/srsLTE/srsLTE/ci/)
    * Coverity (https://scan.coverity.com/projects/srslte)

### CI/CD integration

* Improve Github actions integration (currently x86 builds fail https://github.com/srsLTE/srsLTE/actions)
* Extend test matrix for Github actions or Travis CI for more OSes, compilers, etc.