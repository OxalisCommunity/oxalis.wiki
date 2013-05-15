# Version numbers

The following scheme has been chosen for the maintainance of Oxalis:
`<major>.<minor>.<patch>`

**Major releases**: contains substantial new functionality. Likely not backwards compatible. Switching from SOAP-based START protocol to AS2 will constitute such a major release.

**Minor release**: contains new functionality or large bug fixes. Backwards compatibility is an objective, but can not be guaranteed.

**Patch releases**: Bug fixing only. Backwards compatibility can be expected.

## Compatibility between releases
In general backward compatibility is an objective, however not always easy to achieve. I.e. changing some of the underlying dependencies, might cause problems.

You should consult the release notes :-)

# Release roadmap

<table>
<thead>
<tr><th>Release number</th><th>Timeframe</th><th>Description of contents</th></tr>
</thead>
<tr>
<td>2.0</td><td>End of May 2013</td><td>Collection of statistics for regional authority. Issue #12</td>
</tr>
<tr>
<td>2.1</td><td>June 2013</td><td>Introduces the new certificate regime. Issue #11</td>
</tr>
<tr>
<td>2.2</td><td>April 2013</td><td>Various enhancements like for instance improvement of performance</td>
</tr>
<tr>
<td>3.0</td><td>TBD</td><td>AS2 as replacement or addition to the START protocol</td>
</tr>
</table>

# Change management

To ensure that the PEPPOL network is kept stable, we shall attempt not to publish new releases in these periods:
* June 1st through August 15th
* November 1st through December 31st.

