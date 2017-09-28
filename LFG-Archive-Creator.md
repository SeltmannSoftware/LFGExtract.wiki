	Welcome to the LFG Archive Creator Wiki.  

	LucasFilm Games file archive format:

	 -- HEADER: ALL ARCHIVE FILES (8 bytes) -------------------------------------------------------------------
	 File offset	Length	Field
	 0000-0003	4	'LFG!'
	 0004-0007	4	Length of this part of archive file. Least significant byte first.

	 -- ARCHIVE INFO: FIRST ARCHIVE FILE ONLY (20 bytes) ------------------------------------------------------
	 0008-0014	13	Archive filename, 0 terminated.
	 0015		1	0
	 0016		1	Number of disks (archive files) that make up the total archive.
	 0017		1	0
	 0018-001B	4	Total space needed for all expanded files (in bytes), least significant byte first.

	 -- FILE DATA: REPEATED FOR EACH ARCHIVED FILE (32 bytes) -------------------------------------------------
			4	'FILE'
			4	Length of data (in bytes) that follows for the compressed file, including headers, 
				until next 'FILE' marker or end of archive. Least significant byte first.
	                13	File name, zero terminated.
	                1	0
	                4	Final length of expanded file (in bytes). Least significant byte first.
	                6	Unknown   [2,0,1,0,0,0]  
	 			... Compressed File Data, using PKZ 'implode' ...
	 ----------------------------------------------------------------------------------------------------------

