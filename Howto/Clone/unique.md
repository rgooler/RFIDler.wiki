Cloning a Unique Tag
-----------------------
Launch the RFIDler Console

    RFIDler> set tag unique
    *UNIQUE> uid
    8800F1B052

    *UNIQUE> copy q5
    Configuring VTAG for emulation
    OK

    *UNIQUE> vtag

         Type: Q5
    Emulating: UNIQUE
      Raw UID: FF8C60047C0DA688
          UID: 8800F1B052

         Data:

            0: E601F004 
            1: FF8C6004
            2: 7C0DA688
    
    
    *UNIQUE> clone
    1: FF8C6004
    2: 7C0DA688

    0: E601F004 