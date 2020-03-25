[[_TOC_]]

# EES Integration

How we integrate:

1. Take first few components (Hare, Mero, S3server). :gear: :gear: :gear:
2. Assemble them using Provisioner. :nut_and_bolt: :nut_and_bolt: :nut_and_bolt: :wrench:
3. Put a protective layer of HA on top. :umbrella2:
4. Take another component (e.g., CSM). :gear:
5. Insert it into the integrated system using Provisioner. :nut_and_bolt: :wrench:
6. Update the HA layer. :umbrella2:
7. Goto 4 until all components are integrated. :repeat:
8. You've got an EES. Enjoy! :tada:

## Milestones

* **M1** = integration of the “data path” components (items 1 and 2 in the above list).
* **M2** = M1 + HA for the “data path” components (item 3).
* **M3** = M2 + integration & HA for the “management path” components
  (items 4–6 for CSM and SSPL components).
* **M4** = M3 + [“health checks”][HA requirements 2020-01-14].

[HA requirements 2020-01-14]: https://docs.google.com/spreadsheets/d/1xASlPnlFx1OmhKttbgOweHbmfbXMI6n3Pmp2TSO8ou8/edit#gid=1305517710

See also [EES Hare/HA milestones](https://docs.google.com/document/d/1B46Rfw5mYHyjW1v8OwTIk_XfgK9f5Hk9XA8Evj3C1QY/edit) gdoc.
