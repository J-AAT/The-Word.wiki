# SOP: File Access

## Purpose:
<!-- > [The purpose or rational for the procedure. If there are policies or standards which this procedure exists to meet, reference them here.] -->

<!-- This document will answer the question "How will you write and organize your SOPs?" while also serving as an example of the format. -->

 The purpose of the procedure is to:
+ set in place the method for file access in the network. 
+ All users of the network will comply with methods set in place below. 
+ Failure to follow the methods can result in implicating the network security, and creating exploits for ill-intent.

## Scope:
<!-- [What areas of the organization will be affected.] -->

This document covers:
+ The entirety of EnergyWises users 
+ Outside entities who need to gain case by case access to the network resources.

## Responsibilities:
<!-- > [Who is responsible for implementing, following, reviewing, maintaining, and updating this policy.] -->

+ Implementing: The IT department is responsible for implementing the Network File Access SOP, ensuring its efficiency and security.
+ Maintaining & Updating: The IT department is tasked with maintaining and updating the SOP as needed, adapting to evolving technological and organizational needs.
+ Following: All network users are obligated to follow the established guidelines to protect sensitive information and maintain system integrity.
+ Reviewing: Regular reviews of the SOP will be conducted by the IT security team to identify potential improvements and areas of concern.
+ Collaborating: The IT security team and management will work together during reviews to ensure that the SOP remains effective and up-to-date.


## Prerequisites:
<!-- > [The information, resources, permissions, etc. required to execute this procedure.] -->

Before executing the Network File Access SOP, the following prerequisites must be met:

+ Login Credentials: Users must possess a valid login credential to access network resources.
+ Authorization: Users must have proper authorization for accessing the specific network resources in question.
+ Security Standards: The IT department must maintain up-to-date security standards to facilitate secure file access.
+ Access Permissions: An organized system for managing access permissions is required to control user access to network resources.
+ Data Classification: A clearly defined data classification scheme is necessary to ensure that sensitive information is protected and accessible only to authorized personnel.

## Procedure:
<!-- > [The outline of the activities or sequence of steps for performing the procedure. This should not be overly detailed -- let it capture the shape of the activity to be performed, regardless of how the details of its implementation might change.]

- Begin with a flow chart map of the parts of the procedure being defined. This will become your outline
- Bundle closely related tasks together for concision, especially if they always occur together/in sequence without much deviation
- Work to have 5-7 tasks -- too few and it's not worth reading; too many and it's too hard to read. This is about parsing.
- Now revise the flowchart to match the way you have bundled steps and number each steps
- Write a concise, focused description for each step
- Add a brief opening overview paragraph to describe the topic , inputs, outputs, expected results, and involved roles -->

The procedure for accessing network files consists of the following steps:
+ Users initiate a connection to the network through an approved device, ensuring that they are in compliance with the organization's security policies.
+ Upon connection, the captive portal with RADIUS authentication is presented, prompting users to enter their credentials.
+ After successful authentication, users are granted access to the network resources and file shares available on the Windows Server Domain Controller, in accordance with their assigned permissions and access levels.

This high-level outline captures the essence of the activity, allowing for flexibility in the implementation details, which may evolve as technology and organizational needs change.

References:

The following links were utilized to create this document.

- [So, You Want to Write an SOP?](https://www.thinkhdi.com/library/supportworld/2017/you-want-to-write-an-sop.aspx)
- [37 Best Standard Operating Procedure (SOP) Templates](https://templatelab.com/sop-templates/)
- [SOP-example-template.md](https://github.com/codefellows/seattle-ops-301d6/blob/main/class-15/SOP-example-template.md)
- [ChatGPT](https://chat.openai.com/chat/) - Used for grammatical corrections

## Definitions:

<!-- [What words are used throughout this document and procedure which have specific meanings that must be respected.] -- -->

+ RADIUS Authentication: Remote Authentication Dial-In User Service (RADIUS) is a networking protocol that provides centralized authentication, authorization, and accounting for users who connect to a network. It is commonly used to manage access to network resources.
+ Windows Server Domain Controller: A server that manages security and access permissions for resources within a Windows network domain. The domain controller helps maintain a centralized, organized system for managing user accounts and access to shared resources.
+ Data Classification: The process of organizing data into categories based on its sensitivity and the level of protection required. This helps organizations to manage access to sensitive information and ensure that only authorized personnel can access certain types of data.
+ Network File Access: The ability to access files stored on a computer or server within a network. This can include accessing shared folders, downloading or uploading files, or working on files stored on remote servers.

## Revision History:

+ 3/12/2021 -- "SOP_Template.md" created by Ethan Denny
+ 4/4/2023 -- "SOP_Template.md" changed to "SOP: File Access.md" by JAAT (Tyler Housden)
+ 4/4/2023 -- "SOP: File Access.md" implemented by JAAT (Tyler Housden)