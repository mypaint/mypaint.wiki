> :books: This page is part of a series on [[how you can take part in the MyPaint project|Contributing]]  
> :chart_with_upwards_trend: Status: DRAFT  

### Answering Issues

Sometimes a user support request comes in
without very much substantive information in it,
despite our best efforts to educate people about what makes a good bug report!
These reports can be maddeningly vague,
but should be dealt with as carefully as reports  When handling these,

* Thank the reporter for reporting the issue.
* Gently point them at the [reporting guidelines][reporting].
* Be kind.
  Remember the user may not be technically inclined,
  and that this may be the first report they make.
  We'd like _every_ user to get involved, and not to be discouraged.
* Be honest.
  We may not be able to help every installation,
  but tell them that's a possibility.
  Provide pointers to other forums which may be more helpful.
* Encourage detail, especially about versions and build information.
* No jargon.
* Write simply, at a level comprehensible to a 12 to 14 year old.
  Use the conventions and tools described in our [[writing guide|Writing Documentation#language]].
* Consider making [[FAQ]] entries as a result of the conversation.
* Discourage thread drift, encourage anyone who chimes in with anything
  not confirmed as related to make new issues.
* Triage notes are great as summaries of what's been going on,
  but they are blunt tools.
  Take care to keep them separate from replies, and try not to discourage the reporter.

[guide.reporting]: https://github.com/mypaint/mypaint/wiki/Reporting-Bugs
[guide.contributing]: https://github.com/mypaint/mypaint/blob/master/CONTRIBUTING.md

## Issue Labels

* See [[Fixing Bugs#classifying]]

## Sample messages

* ↓ [[Answering Issues#need-more-info]]
* ↓ [[Answering Issues#user-support-requests]]
* ↓ [[Answering Issues#piggybacked-issue]]

### Need more info

Looks like a `bug` but too little information to allow it to be confirmed or reproduced?

```
Hi there - thanks for the report!
There's not quite enough information in your original report
to move this issue forward, however.
Please read the [bug reporting guidelines](https://github.com/mypaint/mypaint/wiki/Reporting-Bugs).
We need more information about your system,
and more information about your MyPaint installation
if this report is going to be useful to us.
```

### User support requests

If it's a straight-up user support request, point the reporter at other sources of information and close the report fairly quickly.

```
Hi there - thanks for the feedback!

This issue tracker is not for direct user support really. We try to limit it so that each thread is a single fixable issue which can be closed by changing the MyPaint code.
I won't close this report straight away though because sometimes we can help, often the feedback is useful anyway, and sometimes support requests can turn into stuff programmers can actually do something about!

We may not be able to help you straight away here, but don't be discouraged if we can't.
You may find you get more useful feedback from the [MyPaint Community Forums](http://community.mypaint.org/), from Twitter ([@MyPaintApp](https://twitter.com/MyPaintApp), #mypaint), on IRC ([#mypaint on freenode](irc://freenode/mypaint)), or on the [MyPaint mailing list](https://mail.gna.org/listinfo/mypaint-discuss).
```

Label the issue as `request-for-help`, and add a suitable triage note:

```
**TRIAGE NOTE:** looks like a user support request.
This is the wrong forum for direct user support, reporter has been redirected to better places to ask.
This issue should be closed after one week if no further information is forthcoming that would allow it to be progressed to `bug` or `enhancement` status.
```

### Piggybacked issue

These are multiple sub-issues in one big ball of yarn.
Reporters should be strongly discouraged from bundling multiple reports together.

* Try to disentangle the report into its main areas.
* Link the reporter to existing issue threads that look relevant.
* If it has just one clear main topic that doesn't have its own issue yet
and all the other sub-issues look like duplicates,
retitle it and let it become the main report.
* Otherwise, close the issue, and tag it as `duplicate` if any of the sub-issues look like duplicates.

```
Hi there - thanks for reporting!

Unfortunately I can't take this report any further
because there are too many problems bundled into this single issue.
This issue tracker only operates effectively when there's a single problem in each issue thread.
Please can you split out each of the following topics,
and make a fresh issue report about each one?

* [TOPIC1]
* [TOPIC2]
* [...]
* [TOPICn]

Read the [issue reporting guidelines](https://github.com/mypaint/mypaint/wiki/Reporting-Bugs)
before you split these topics out,
and don't forget to search the tracker just in case someone has already reported the problem.

You can mention this original issue as `#NNN` [REPLACE] in your split-out issue reports.
However, because we cannot deal with piggybacked issue reports sensibly and in a timely fashion,
I am closing this original report.

Thanks for the feedback, and I hope our (somewhat strange) policy isn't too scary.
We only ask that topics get split up so that they can be dealt with and closed meaningfully.
```

```
Hi there -

There's a lot to discuss in this one report.
In future, please split reports into separate issues
if it looks like there are lots of different problems.

It looks like there's one main topic to this thread,
so I'm going to retitle it and let this issue stand for this one main problem.
All the other issues should be reported separately,
and we won't be dealing with them as part of this issue.

Please can you split out each of the following topics,
and make a fresh issue report about each one?

* [TOPIC1]
* [TOPIC2]
* [...]
* [TOPICn]

Read the [issue reporting guidelines](https://github.com/mypaint/mypaint/wiki/Reporting-Bugs)
before you split these topics out,
and don't forget to search the tracker just in case someone has already reported the problem.
You can mention this original issue as `#NNN` [REPLACE] in your split-out issue reports.

Thanks for the feedback, and I hope our (somewhat strange) policy isn't too scary.
We only ask that topics get split up so that they can be dealt with and closed meaningfully.
```

```
Some of the issues you mentioned look like duplicates of existing issues.
Can you please look at [#NNN, #MMM, ...] and maybe add your voice there?
```

```
**TRIAGE NOTE:** piggybacked issue report.
Closed: requested reporter to split out each sub-issue into a new topic.
```

```
**TRIAGE NOTE:** piggybacked issue report.
Resolved and continue: issue has been retitled.
```