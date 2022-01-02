# Agenda

## Introductions

- @stanislaw
- @fkromer

## Understanding the use cases for Web UI / Backend

- Requirements baselining, diff functionality
- Create a StrictDoc backend
- User Interface (a MVP to start but backend first)

## Discuss the flexibility of ReqIF compared to CSV

As per this comment: https://github.com/doorstop-dev/doorstop/issues/361#issuecomment-1003585745, see also https://github.com/doorstop-dev/doorstop/issues/104#issuecomment-395424927.

[ReqIF implementation guide](https://www.prostep.org/fileadmin/downloads/PSI_ImplementationGuide_ReqIF_V1-7.pdf) attempts to harmonize the ReqIF developments. There is a hope that a generic second-stage parsers/converters can be implemented to support this guideline and it will work for most of the ReqIF tools as long as they also follow the same guideline.

## Design Web UI Backend #566 discussion:

- Format for exchanging data between client and server is not clear.

## Outcome

We want to focus on the baselining feature for the moment. A CLI command that compares two versions of the same SDoc document.

