# Phase 1 testing

In phase 1, the main concern is figuring out the degree to which the encoder is compacting temporal information. To this end, the main test is seeing how well a network performs (it should perform very poorly) on a task where frames are randomly shuffled.

To test a network's performance on shuffled frames, you can run `python test-phase1.py`. The relevant configuration details are found in the `test_conf_1` folder.

# Phase 2 testing

In phase 2, the main objective is replicating the vernier dominance plot. To do so, simply run `python test.py`. The relevant configuration details are found in the `test_conf_1` folder.