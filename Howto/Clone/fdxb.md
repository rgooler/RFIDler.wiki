Cloning a FDXB Tag
-----------------------
Launch the RFIDler Console

    RFIDler> set tag unique
    *FXDB> uid
    A00124000270601654

    *FXDB> copy q5
    Configuring VTAG for emulation
    OK

    *FXDB> vtag

         Type: Q5
    Emulating: FXDB
      Raw UID: 002DBB0C242201F88040747D68040201
          UID: A00124000270601654

         Data:

            0: E600F0E8
            1: 002DBB0C
            2: 242201F8
            3: 8040747D
            4: 68040201
            

    *FXDB> clone
    1: 002DBB0C
    2: 242201F8
    3: 8040747D
    4: 68040201

    0: E600F0E8