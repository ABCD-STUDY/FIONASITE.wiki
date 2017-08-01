Where do you place the FIONA system?
------------------------------------

At UCSD we place FIONA inside the scanner control room. That way we have the fastest transfer rate from the scanner to the machine, which in turn will forward the data to the Data Analysis and Informatics Core (DAIC) at UCSD. The amount of data transferred for each scan is about 150GB. If your site has a sufficiently fast connectivity and you control the firewall configuration, you could place the box anywhere in your institution.
Cautionary note: At UCSD we have a medical center network which is especially secured. That network does not allow direct connections of machines to the scanner. We have to place the FIONA inside the medical center network and allow scp (secure copy) for p-files and DICOM (for image files) connectivity between the scanner and FIONA.

It might happen that we will be scanning in parallel two kids on two MRIs at the same time. Will this be a problem?
-------------------------------------------------------------------------------------------------------------------

We expect this configuration to work (single FIONA connected to 2 or more scanners). Please perform tests at your institution. In case both scanners send data at the same time the transfer speed will be slower (half) but it should not fail. The slow transfer speed can be alleviated by providing a fast connection to at least one of the scanners. Using the 10Gb connection and/or a single switch between scanner and FIONA transfer times are not expected to exceed a couple of minutes - probably the transfer to FIONA is done while the child gets off the table.
Sending the data from FIONA to the DAIC can be done at a later point, please contact us for the details of this setup.

Does the system use Java?
-------------------------

No, it does not.

Does FIONA have any interaction with Active-Directory?
------------------------------------------------------

The system will not provide general purpose site accounts, therefore we hope that a small number of local user accounts are sufficient. Sites will have administrator rights to implement site specific changes to this polic\
y in collaboration with the DAIC.

The IPMI configuration interface does support Active Directory integration for IT administrators. The system can be used to remotely reboot the system and to verify its correct operation.

Who will setup usernames and passwords for accessing the web client?
--------------------------------------------------------------------

Sites will have an administrator account for the setup of web-client users directly from the web-interface. The DAIC will also be able to create accounts remotely if access to the site FIONA is provided to the DAIC.

Does the web client use SSL?
----------------------------

Yes, we are using let’s encrypt (https://letsencrypt.org/) to provide ssl only connections to the FIONA web interface.

What type of Database is used?
------------------------------

We are using flat-file structures in json format for the limited amount of meta data storage required on each machine. Most of the data stored on the machine is binary (DICOM files and vendor specific p-file formats).

Will any automatic security patching of the Operating System be taking place?
-----------------------------------------------------------------------------

FIONA system is running CentOS 7.2 with automatic updates of security relevant patches. This might require system restarts to apply some of the patches that are automatically installed. After a restart the system is expected to be accessible again.

Will subjects be de-identified at any point in the data transfer? If so at what point in the process?
-----------------------------------------------------------------------------------------------------

We are using a centralized participant ID system to identify our subjects. Those GUID’s should be used on the scanner and nothing else to identify ABCD participants. Therefore, in the best of all worlds, we don’t need anonymization as no PII data is entered on the scanner console.

That said, we will scrub a selection of DICOM tags (based on DICOM's E Attribute Confidentiality Profiles) on FIONA as they arrive from the scanner and before they are permanently saved or send off to our central data collection site. We want to be careful with the process of anonymization of private tags as some are needed for data processing (distortion correction). Having a centralized on-site anonymization procedure implemented inside FIONA will help us to improve the overall data quality of our study.

