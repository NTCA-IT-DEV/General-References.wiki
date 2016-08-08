a.	**Adoption tab fixes:**

    > i.	  Changed Adoption data override, only if Adoption data was not null. So it would use historical value, if Adoptions change data was null.

    > ii.  Upgraded Bootstrap and JQuery libraries had an issue with Windows line breaks in the comments section. Had to strip and replace line breaks with spaces for display.

    > iii.  Updated the open RSA check and separated it from Prefund Addendum, so they would be treated separately. So initial startup would show proper status message and allow for new Adoptions by the member.

    > iv.   Made sure member could not recreated a Prefund Addendum or Adoptions if one 
was created previously by rBill or Adoptions. 

    > v.	  Accounted for additional Benefit Connector differences from originally planned responses.

b.	**RSA Adoptions PDF:**

    > i.	   Left justified the amount field in the Prefund Addendum Acknowledgement Letter.

    > ii.   Tried several times to move it further left, but Adobe does not allow for field overlap.

    > iii.  Made sure amount field type displayed “$” on Prefund Addendum Acknowledgement Letter.

    > iv.   Expanded Acknowledgement Letter Amount to allow for larger amounts.