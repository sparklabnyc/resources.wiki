## Intro to Reproducible Research

### Overview
Scientific findings and evidence are strengthened if they can be replicated and confirmed by other researchers. Transparency in research, through documentation and Open Access, allows others to reproduce and add to your results. New researchers can reuse data or code from prior projects to verify old findings or develop new analyses.

### Definitions

**Reproducible**: A study is reproducible when independent researchers can use the same data and code provided by the original authors to obtain the same results.

**Replicable**: A study is replicable when independent researchers collect new data and follow the same experimental or analytical procedures as the original study and still arrive at the same findings.

### Why does Reproducibility Matter 

Reproducibility isn't just about being able to rerun code. It's about being able to build on the foundation that the study establishes. Reproducibility promotes scientific integrity, collaboration, and equity. 

### Benefits and Risks

There are many benefits to having your study be reproducible:
  - Verification: Others can independently check results and methods
  - Reuse: Code and Data can be used to support new studies
  - Peer Access: Leads to faster peer reviews and more citations
  - Educational Utility: Trains students and emerging researchers

But it also comes with some drawbacks:
  - Time and Effort: Writing reproducibly will take more time and planning. Documentation will take longer and needs more guidance
  - Data Sensitivity: Not all data can be shared due to restrictions and guidelines.
  - Fear of Error Exposure: Some researchers may hesitate to share code that might reveal errors or mistakes

## Open Research
Open research aims to transform research by making it more reproducible, transparent, and collaborative. Open research is the practice of making research data and code publicly accessible.

To achieve this, each element of the research process should:

* _Be publicly available_: It is difficult to use and benefit from knowledge hidden behind barriers, so make the code and data accessible.
* _Be reusable_: Research methods need to be licensed appropriately, so that prospective users know any limitations on reuse.
* _Be transparent_: Provide clear statements of how the research findings were produced and what they contain.

Open Research aims to encourage collaboration and continuation. It is also a nice habit to document your work.

* _Open Data_: Documenting and sharing research data openly.
* _Open Source Software_: Documenting research code and methods.
* _Open Hardware_: Documenting designs, materials, and other relevant information related to hardware.
* _Open Access_: Making all published outputs accessible for use and impact.
* _Open Notebooks_: An emerging practice where emerging researchers make their entire research process publicly available.

## Version Control
The work of many contributors in the group needs to be managed into a single set of shared working documents. The management of changes or additions made in a file or project is called versioning. Reproducibility requires providing the code and data used to create a figure. In practice, the data and code are changed regularly, but you must record when these changes are made and why. Version control is a method to record changes made in a file so you and your collaborators can track its history and review any modifications. GitHub is a powerful tool for version control and is recommended because it allows contributors to see the versions and changes, as well as make additions.

Version control is essential for collaborative projects where many people work on the same data or code at the same time and build on each other’s work. With a version control system, the changes made by different people can be tracked and often merged automatically, saving a significant amount of manual effort. Your findings will be easier to reproduce and build upon. Additionally, version control hosting services like GitHub, GitLab, and others offer structured ways to communicate and collaborate, such as through pull requests, code reviews, and issues.

## Code Reproducibility 

### Introduction


### Reproducible Environments


### Code


### Data


### Documentation and Notes


### ReadMe


### Directory


### Best Practices


## [Code Reproducibility Exemplar](https://github.com/sparklabnyc/usa_floods_mortality_2024)

TBC

## Licensing 
Licensing is a critical component of reproducible and open research. It determines how others may use, adapt, and share your work. A good licensing choice protects your rights while enabling collaborative reuse. Without a license, others cannot legally use your work.

### What is Licensing

Licensing governs the legal use of intellectual property, including:

- **Copyright**: Granted to authors of original works (code, papers, images, datasets).
- **Patents**: Protect inventions or processes, often not applicable to most open research outputs.
- **Trademarks**: Protect logos and names used for branding a tool, software, or service.

### Types of Licenses

| Type           | Description                                                                 |
|----------------|-----------------------------------------------------------------------------|
| **Proprietary**   | Grants users the right to use software while the developer retains ownership and control over the software's intellectual property (default if no license is provided)  |
| **Permissive**    | Allows users to freely use, modify, and distribute the software with minimal restrictions (e.g., MIT, BSD, Apache 2.0). |
| **Copyleft**      | Allows users to freely use, modify, and distribute the software, as well as any derivative works, but with the condition that these freedoms are preserved in any redistributed versions |
| **Restrictive**   | Limits reuse for specific purposes only (e.g., non-commercial, research only). |

For Stored Data and Code, you can place a LICENSE file in your GitHub repo.

## Citations and Attribution
Citations and attribution are crucial in academic and research settings for acknowledging the intellectual contributions of others. 

In reproducible research, citations and attribution are very critical. Providing proper attribution allows all contributors to receive appropriate credit and allows for greater transparency. It allows others to build on your work and verify the findings. 

To do so, use licenses that require attribution and acknowledge the work of contributors, use automatic citation managers such as Zotero to cite, and provide all research objects.