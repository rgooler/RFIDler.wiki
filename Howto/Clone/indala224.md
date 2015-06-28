Cloning a Indala224 Tag
-----------------------
Launch the RFIDler Console

    RFIDler> set tag indala 224
    *INDALA224> uid
    000000025AA9A530310EEBA4645E20B7A792B831DD3C58D27A727B2B

    *INDALA224> copy q5
    Configuring VTAG for emulation
    OK

    *INDALA224> vtag

         Type: Q5
    Emulating: INDALA224
      Raw UID: 000000025AA9A530310EEBA4645E20B7A792B831DD3C58D27A727B2B
          UID: 000000025AA9A530310EEBA4645E20B7A792B831DD3C58D27A727B2B

         Data:

            0: E600F01E
            1: 00000002
            2: 5AA9A530
            3: 310EEBA4
            4: 645E20B7
            5: A792B831
            6: DD3C58D2
            7: 7A727B2B

    *INDALA224> clone
    1: 00000002
    2: 5AA9A530
    3: 310EEBA4
    4: 645E20B7
    5: A792B831
    6: DD3C58D2
    7: 7A727B2B
    
    0: E600F01E