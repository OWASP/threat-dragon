# Contributing to OWASP Threat Dragon

## Note that Threat Dragon is not participating in Google Summer of Code (GSoC) 2027

Threat Dragon is a community project and new contributors are always welcome

When contributing:

* follow our restrictions on the [use of (generative) AI](#use-of-ai) for both issues and pull requests
* see if there is [already an issue][issues] for what you want to do
* get started by following the [developer notes][dev]
* keep the test coverage high with unit tests and functional tests
* manually test your changes for basic functionality and regressions

## Ground rules

Please make sure your issues and pull requests are well thought out
and actually work, you will then get a better response.

* follow our [Code of Conduct](code_of_conduct.md)
* ensure that [unit tests][unit] have been extended or created for any code changes
* if the contribution changes the functionality then ensure that the [functional tests][e2e] are created or modified
* the use of generative AI is not prohibited but must be declared in the [pull request](#use-of-ai-for-coding)
* do not use AI for documentation or demo models, this needs human thought and brevity
* the main repository only accepts [signed commits][signed-commits], otherwise the contribution will be rejected

### Contributor etiquette

Github issues are used to coordinate contributions and keep track of progress towards each milestone:

* select an issue from the project board for the section you want to work on
* if this issue is free ask for it to be assigned to you
* if the issue has already been assigned then coordinate with the existing owner
* if there is not an existing issue that describes your content then [suggest one][issues]
* provide your contributed content as a [pull request][request]
* you **must** be assigned the issue before submitting a pull request

Only submit a pull request after being assigned the issue, otherwise it is very likely to be closed with prejudice

### Contributor Access

Regular contributors may be granted "Write" or "Maintain" access to this repository.
These roles grant elevated permissions, including the ability to push code.

Elevated access may be removed after 12 months of inactivity to reduce the risk of
account takeover. Access can be restored if a contributor becomes active again.

## Got a Question or Problem?

If you have a question or problem relating to using Threat Dragon then the first thing to do is to check the
[Frequently Asked Questions][faqs] tab on the [OWASP project page][project].
Threat Dragon documentation is [available online][docs].

If this does not help then one of the [leaders / collaborators][leaders] should be able to help.

## Found an Issue?

If you have found a bug then raise an issue on [Threat Dragon][raise], and make sure you have logged into github first.
You must use the bug-report template provided, otherwise it will be regarded as AI-slop and discarded.

It is worth checking to see if its [already been reported][issues],
and including as much information as you can to help us diagnose your problem.

Note that you **must** follow the rules for any [use of AI](#use-of-ai-for-issues) in the bug report.

## Found a Vulnerability?

If you think you have found a vulnerability in Threat Dragon then please report it
to our [leaders / collaborators][leaders].

We are always very grateful to researchers who report vulnerabilities responsibly and are very happy
to give all credit for the valuable assistance they provide.

## Have a Feature Request?

If you have a suggestion for new functionality then you can raise this request as an issue on [Threat Dragon][request].
You must use the feature template provided, otherwise it will be regarded as AI-slop and discarded.

Worth checking to see if its [already been reported][issues],
and include as much information as you can so that we can fully understand your requirements.

Note that you **must** follow the rules for any [use of AI](#use-of-ai-for-issues) in the feature request.

## Coding

There is lots of coding to be done! Threat Dragon welcomes contributions and issues: [TD github repo][issues]

Having said that, Threat Dragon is an open-source project run by volunteers in our spare time;
we may not be able to respond quickly nor provide support to any great extent.

The best chance of success for a pull request to be reviewed and accepted:

1. make sure there is an existing issue that the pull request is solving / fixing
2. request that you are assigned this issue **first**
3. once the pull request is ready, provide a short but informative title
4. provide enough description to explain how Threat Dragon worked before and works after the change
5. extend the unit tests and functional tests to show the change working as expected
6. the pull request must provide one change only, if there are further changes use further pull requests
7. if coding using [generative AI](#use-of-ai-for-coding);
  you must understand fully the changes and keep sprawl to a minimum
8. ensure the GitHub Actions are passing; a [local script][pr-script] is available
  to help debug if you need it.

We appreciate contributions always,
but make sure you have been **assigned the issue** before you submit any pull request
otherwise the pull request is very likely to be discarded.

Note that you **must** follow the rules for any [use of AI](#use-of-ai-for-issues) in the pull request.
This includes using the pull request template provided, otherwise the contribution will be regarded as AI slop and discarded.

### Use of AI

Threat Dragon is a project that is used globally by many organizations;
therefore the code base has to be coherent and functional.
Avoid using generative AI for any issues, pull requests, comments and discussions.

If it truly is genuinely helpful to use generative AI then it **must** be declared
for pull requests or when creating / commenting on issues.
Failure to do this may result in the pull request or issue being closed or even deleted.

It is forbidden to use AI for documentation or demo models,
if this was allowed then the project would unravel into AI ambiguity

There are various reasons why the project leaders have had to adopt this robust approach, some of them are:

* when used to generate documentation pages the content is often verbose and incorrect; documentation has to be correct
* generative AI code often just does not work.
  For example it can refer to functions that do not exist and can use an incompatible coding style
* AI assisted pull requests often do not split out changes into individual pull requests
* issues created with AI assistance are often verbose and of low priority

Be mindful that the leaders and maintainers of Threat Dragon are volunteers with their own day jobs;
we do this on our own time for the benefit of the open source community and OWASP in particular.
AI slop drains maintainers' time and is actively harmful to this project.

#### Use of AI for coding

The Threat Dragon community is surprisingly large and is fully international.
This means that careful attention to detail is required in every change we integrate,
otherwise we risk breaking things for a lot of people.
Maintainer time and attention is very limited,
so it is important that changes submitted for review have to be coherent.

The use of tools that help write code is encouraged but any proposed changes
must be understood and briefly documented when submitting the pull request.

**Do not submit an AI-generated PR you haven't personally understood and tested**, as this wastes maintainers' time.
Pull requests that appear to violate this guideline will be closed without review.

#### Use of AI for issues

Contributors to Threat Dragon are expected to create issues with a clear aim,
and must avoid wasting the maintainers' time with long or sloppy writing.
A good rule of thumb is that if the submitter can not carefully read any LLM output that they have generated,
then nobody else will want to read it either.

**Clear and concise issues about bugs/features** that actually require discussion and fixing will be considered,
but long AI-generated issues may be closed without review.

----

Threat Dragon: _making threat modeling less threatening_

[dev]: https://www.threatdragon.com/docs/development/development.html
[docs]: https://www.threatdragon.com/docs/
[e2e]: https://www.threatdragon.com/docs/testing/e2e.html
[faqs]: https://owasp.org/projects/threat-dragon#div-faqs
[issues]: https://github.com/OWASP/threat-dragon/issues
[leaders]: https://github.com/OWASP/www-project-threat-dragon/blob/main/leaders.md
[pr-script]: ./scripts/td-pr-check.sh
[project]: https://owasp.org/projects/threat-dragon
[raise]: https://github.com/OWASP/threat-dragon/issues/new?assignees=&labels=bug&template=bug_report.md&title=
[request]: https://github.com/OWASP/threat-dragon/issues/new/choose
[signed-commits]: https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification
[unit]: https://www.threatdragon.com/docs/testing/unit.html
