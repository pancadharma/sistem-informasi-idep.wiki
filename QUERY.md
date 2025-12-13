SELECT mp.nama AS DonorName, tp.nama AS ProgramName, COUNT(tpp.id) AS NumberOfDonations FROM mpendonor AS mp JOIN trprogrampendonor AS tpp ON mp.id = tpp.pendonor_id JOIN trprogram AS tp ON tpp.program_id = tp.id GROUP BY mp.nama, tp.nama ORDER BY mp.nama, tp.nama;



SELECT mp.id AS donor_id, mp.nama AS donor_name, COUNT(tpp.id) AS donation_count FROM mpendonor AS mp LEFT JOIN trprogrampendonor AS tpp ON mp.id = tpp.pendonor_id GROUP BY mp.id, mp.nama ORDER BY donation_count DESC, donor_name ASC;