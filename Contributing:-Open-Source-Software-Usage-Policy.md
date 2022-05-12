## Open source use

We encourage developers to utilize open source software to meet common programming needs which solve problems outside of our core business model. This allows us to focus on the most important aspects of development, which using community-tested-and-supported tools to support our work. That said, with the abundance of such software, we must be selective with which specific libraries we use.

Below are guidelines for determining whether an open source library can used by our project. Any libraries not meeting these criteria must be approved by the project manager AND at least one other senior developer on the team.

### 1) Adoption and Maturity

The open source library should be at least 6 months old, and have at least 1,000 verified downloads. This information can be found on the official package management websites, such as RubyGems for Ruby dependencies, or NPMJS.com for Javascript/Node dependencies.

### 2) Community Activity

The open source library should be supported by a team or community, as opposed to an individual developer.

### 3) Licensing

As Aidin is a commercially-sold application, usage of open source software must be released with the appropriate licenses in order for it to be used with our software. As such, any open source component licensed under the following commonly-used licenses are allowed:

- Mozilla Public License, 1.0, 1.1 and 2.0 variants
- MIT License
- Berkeley Software Distribution (BSD), 3-clause, 2-clause and 0-clause variants
- Apache License, 1.0, 1.1 and 2.0 variants
- Common Development and Distribution License (CDDL)
- Unlicense / Public license

Additionally, any open source component under the following less-commonly used licenses are also allowed:

- PostgreSQL License
- Python Software Foundation License
- Public Domain
- Artistic License
- zlib/libpng License
- PHP License
- ICU License
- Eclipse Public License

A full list of acceptable licenses lives here: https://github.com/myaidin/aidin-next/tree/master/doc/dependency_decisions.yml

You can access this more readable by installing the `license_finder` gem, and running `license_finder permitted_licenses list`.

If a license is not already listed here, it is probably not safe to use; minimally, it will require approval.

Components with the following licenses are _probably_ OK, but must be read in detail and approved before use:

- GNU Public License (GPL), v2 and v3
- Lesser GNU Public License (LGPL) 

Software under the following licenses can not be used:

- Affero General Public License (AGPL)
- Server Side Public License (SSPL)
- Confluent Community License
- Redis Source Available License
- Any license bearing a Commons Clause addendum
- Open Software License (OSL): is a copyleft license. In addition, the FSF recommend against its use.