This repo leverages a large set of labels to help the core team understand the priority of issues as well the area in which the issues apply. It’s important to understand how these labels are used to understand not only the state of issues, but also to verify that the issue you’ve encountered (or the feature you’re about to write) isn’t already in the database.

## Workflow

The following labels are used to track issues through their lifecycle:

[![image](https://cloud.githubusercontent.com/assets/3804346/11516889/18b8de2c-983b-11e5-833d-66b62adc32aa.png)](https://github.com/dotnet/roslyn/labels/0%20-%20Backlog)

[![image](https://cloud.githubusercontent.com/assets/3804346/11516908/3e85c502-983b-11e5-8b77-03835a0270a1.png)](https://github.com/dotnet/roslyn/labels/1%20-%20Planning)

[![image](https://cloud.githubusercontent.com/assets/3804346/11516922/56fc7ef0-983b-11e5-92d2-e0f831fbca5d.png)](https://github.com/dotnet/roslyn/labels/2%20-%20Ready)

[![image](https://cloud.githubusercontent.com/assets/3804346/11516927/68b1d442-983b-11e5-834e-ca28bd27e4fe.png)](https://github.com/dotnet/roslyn/labels/3%20-%20Working)

[![image](https://cloud.githubusercontent.com/assets/3804346/11516934/75c29fc2-983b-11e5-9544-db303562d59d.png)](https://github.com/dotnet/roslyn/labels/4%20-%20In%20Review)

A feature will initially end up on the **Backlog**, and may gradually make its way through **Planning**.  At some point, it may be **Ready** to implement.  The assigned developer will start **Working** on the change, and finally put it **In Review** when ready to submit a PR for review.  (Only one of these progress labels should be on the issue at any time.)

## Features

The following labels are feature-specific:

[![image](https://cloud.githubusercontent.com/assets/3804346/11516979/a319bcee-983b-11e5-8df3-af1fabc4f9a2.png)](https://github.com/dotnet/roslyn/labels/Feature%20Specification)

[![image](https://cloud.githubusercontent.com/assets/3804346/11517003/bb9cc93c-983b-11e5-878d-10e07a9cb5eb.png)](https://github.com/dotnet/roslyn/labels/Story)

[![image](https://cloud.githubusercontent.com/assets/3804346/11517022/d1d2b2e8-983b-11e5-89e8-dfa007e27c01.png)](https://github.com/dotnet/roslyn/labels/Design%20Notes)

Each feature has, at the very minimum, a **Feature Request**, and that’s the label you should use to search through planned feature work.

Ideally, features that we work on should be part of a theme, so that we don’t end up delivering an unfocused “bag of hammers” to customers and instead are thoughtful about how new features work together and what problems they are solving.

Features which are approved will eventually have **Feature Specifications** defined for them, either in the issue itself or in a separate (linked) issue.  Similarly, **Design Notes** may be created for the feature if the design isn’t trivial.

## Bugs

Bugs are, fittingly, described by this label:

![image](https://cloud.githubusercontent.com/assets/20570/11489728/d23b2a72-9786-11e5-8fce-a467a8a1afab.png)

Although more often seen with **Feature Requests**, a **Bug** might also have **Design Notes** if sufficient complex (although it’s arguable that the Bug should probably be considered a feature at that point). 
Sometimes, however, the person opening the issue might not be sure if it’s a bug or not, and indicates that perhaps they might not understand how the product is supposed to work. In that case, the **Question** label is used instead until it’s determined that the issue is instead a bug, or the question is answered:

![image](https://cloud.githubusercontent.com/assets/20570/11489769/29e917e8-9787-11e5-8e4f-4947f9fa53f4.png)

Finally, if the issue is specific to a test (i.e., a bug in the test, as opposed to a bug found by a test), the **Test** label should be used:

![image](https://cloud.githubusercontent.com/assets/20570/11489780/41cbbeec-9787-11e5-86ee-cd733a7fdb1d.png)

Bugs (and questions) can be augmented with other labels that further define their urgency, their impact, or their progress.

## Urgency

![image](https://cloud.githubusercontent.com/assets/20570/11489790/6563c250-9787-11e5-9c4a-63c462d00443.png)

These labels call out bugs that need particular attention:
- **Now**:  People are badly blocked with no workaround; the issue has priority over any other work, and ideally will be resolved within 24 hours.
- **Soon**:  People can work around the issue but it’s painful.  The issue must be resolved during the current sprint.

## Progress pre-resolution

![image](https://cloud.githubusercontent.com/assets/20570/11489812/8ce9d9e0-9787-11e5-8d00-c95d146ec3db.png)

The labels define how a bug was resolved when the issue was closed:
- **Answered**:  This applies only to Questions, and is self-explanatory.
- **By Design**:  The behavior reported in the issue is actually correct.
- **Duplicate**:  An earlier issue is already tracking this behavior (the developer resolving a duplicate should link to the other issue in the text).
- **External**:  It was a real bug, but not in the code in this repo.  (A link to the actionable issue on the alternate database/repo should be listed in the text of the bug.)
- **Fixed**:  Self-explanatory.
- **Not Applicable**: The issue is not relevant to code in this repo and is not an external issue. 
- **Not Reproducible**:  The developer couldn’t reproduce the bug.
- **Won’t Fix**:  A real bug, but Triage feels that the issue is not impactful enough to spend time on.

## Verification post-resolution

![image](https://cloud.githubusercontent.com/assets/20570/11489846/caa201d6-9787-11e5-9e4c-22090b92a666.png)

These labels apply to bugs which have been fixed and closed; second-party validation is subsequently required to ensure that the fix really works.  The verification must be done against a build containing the fix (i.e., a code review is not sufficient).
- **Verification Not Required**:  The fix is validated automatically by metrics, and manual validation isn’t required, so this issue can be safely ignored when determining the list of “closed by not verified” issues.
- **Verified**:  The fix was verified by a second party and so this issue can be safely ignored when determining the list of “closed by not verified” issues.

## Documentation
 
![image](https://cloud.githubusercontent.com/assets/20570/11489888/3a8b8f76-9788-11e5-9499-e7ba3c127aed.png)

**Documentation** should be considered an issue type just like bugs and features.  The label is not intended to be applied to bugs or features that need documentation; rather, it is applied to a separate issue that *tracks* the documentation of the feature or a bug for which it was created and to which it is linked.

The label applies to both new documentation and to documentation that requires changes.

## General
The following labels apply to both feature requests and bugs.

## Blocked

![image](https://cloud.githubusercontent.com/assets/20570/11489920/9e85f1a6-9788-11e5-85c2-32159d0a194b.png)

Progress on the issue is **Blocked**, either due to waiting for another code change, or possibly on customer feedback, or some other thing not fully under the control of the assignee.  The issue will contain text as to why it’s blocked.


## Discussion

![image](https://cloud.githubusercontent.com/assets/20570/11489957/ee4b33ae-9788-11e5-9b7b-fc6cd31d42bb.png)

The intent of the **Discussion** tag is to precisely that – to have a discussion that it not necessarily related to a concrete bug or feature.

## Need More Info

![image](https://cloud.githubusercontent.com/assets/20570/11489989/46b6e100-9789-11e5-9498-e1ee58fb5e2e.png)

The issue lacks enough info to make progress on it (e.g. spec data for a feature, repro steps for a bug).  The developer will attempt to contact the person opening the issue to get more info.  After some reasonable amount of time, if the issue creator does not respond, the issue will be closed (and resolve as **“Not Reproducible”** if a bug). 

## New Language Features

The **New Language Feature - \<Feature Name\>** labels track issues related to language features under active development. These labels are deleted when their corresponding language feature becomes part of the official language and its feature flag has been removed.

## PR For Personal Review Only

![image](https://cloud.githubusercontent.com/assets/20570/11490026/ad00f63a-9789-11e5-9ffe-1615366f90fc.png)

The PR doesn’t require anyone other than the developer to review it – it might simply be a test of the infrastructure, or a minor change to repo documentation, or code changes that are never intended to be actually merged in.