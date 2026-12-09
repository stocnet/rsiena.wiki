    ###################    RscriptSienaTimeTest.r    ################################
    #
    # This is an R script to illustrate the use of the
    # SienaTimeTest function, constructed by Josh Lospinoso,
    # implementing a test for time homogeneity
    # applying the score-type test developed by Michael Schweinberger.
    # Reference:
    # Lospinoso, J.A., Schweinberger, M., Snijders, T.A.B, and Ripley, R.M.
    # "Assessing and Accounting for Time Heterogeneity
    #          in Stochastic Actor Oriented Models".
    # Advances in Data Analysis and Computation  (2011), 5, 147-176.
    # Also see Section 9.2, "Testing for Time Homogeneity", in
    # Snijders, T.A.B., and Steglich, C., 
    # "Stochastic Actor-Oriented Models for Longitudinal Networks"
    # Cambridge University Press, 2027;
    # and the sections "Time heterogeneity in model parameters" and
    # "Testing time heterogeneity in parameters" in the Siena manual .
    #
    # R script written by Tom Snijders.
    # Version December 8, 2026.
    
    ###############################################################################
    
    # Read the van de Bunt data.
    # This data set is described in Section 2.3.1 of Snijders & Steglich (2027).
    #
    # You may read the data outside of R, but from within R the following may work:
    
    download.file("https://www.stats.ox.ac.uk/~snijders/siena/vdBunt_data.zip",
                                                            destfile='vdb.zip')
    unzip('vdb.zip')
    
    # Then continue with reading into this R session
    # the files that now were put in your working directory:
        vdb.w0 <- as.matrix(read.table("VRND32T0.DAT"))
        vdb.w1 <- as.matrix(read.table("VRND32T1.DAT"))
        vdb.w2 <- as.matrix(read.table("VRND32T2.DAT"))
        vdb.w3 <- as.matrix(read.table("VRND32T3.DAT"))
        vdb.w4 <- as.matrix(read.table("VRND32T4.DAT"))
        vdb.w5 <- as.matrix(read.table("VRND32T5.DAT"))
        vdb.w6 <- as.matrix(read.table("VRND32T6.DAT"))
        vdb.attr <- as.matrix(read.table("VARS.DAT"))
    
        vdb.w0[vdb.w0 %in% c(6,9)] <- NA
        vdb.w1[vdb.w1 %in% c(6,9)] <- NA
        vdb.w2[vdb.w2 %in% c(6,9)] <- NA
        vdb.w3[vdb.w3 %in% c(6,9)] <- NA
        vdb.w4[vdb.w4 %in% c(6,9)] <- NA
        vdb.w5[vdb.w5 %in% c(6,9)] <- NA
        vdb.w6[vdb.w6 %in% c(6,9)] <- NA
    
    # Recode 4 (acquaintance) and 5 (difficult) to no tie
    
        vdb.w0[vdb.w0 %in% c(4,5)] <- 0
        vdb.w1[vdb.w1 %in% c(4,5)] <- 0
        vdb.w2[vdb.w2 %in% c(4,5)] <- 0
        vdb.w3[vdb.w3 %in% c(4,5)] <- 0
        vdb.w4[vdb.w4 %in% c(4,5)] <- 0
        vdb.w5[vdb.w5 %in% c(4,5)] <- 0
        vdb.w6[vdb.w6 %in% c(4,5)] <- 0
    
    # Use the "friendly relation" relation by recoding:
    
        vdb.w0[vdb.w0 %in% c(1,2,3)] <- 1
        vdb.w1[vdb.w1 %in% c(1,2,3)] <- 1
        vdb.w2[vdb.w2 %in% c(1,2,3)] <- 1
        vdb.w3[vdb.w3 %in% c(1,2,3)] <- 1
        vdb.w4[vdb.w4 %in% c(1,2,3)] <- 1
        vdb.w5[vdb.w5 %in% c(1,2,3)] <- 1
        vdb.w6[vdb.w6 %in% c(1,2,3)] <- 1
    
    # Use waves 1-5:
        friends <- as_dependent_rsiena(array(c(vdb.w1,vdb.w2,vdb.w3,vdb.w4,vdb.w5),
                       dim=c(32, 32, 5)))
    # Attributes:
        sex     <- as_covariate_rsiena(vdb.attr[,1])
        program <- as_covariate_rsiena(vdb.attr[,2])
        smoke   <- as_covariate_rsiena(vdb.attr[,3])
    
        vdb.data <- make_data_rsiena(friends,sex,program,smoke)
        vdb.eff <- make_specification(vdb.data)
    
    # Model specification:
        vdb.eff <- set_effect(vdb.eff, list(transTrip, transRecTrip))
        vdb.eff <- set_effect(vdb.eff, list(egoX, altX, simX), covar1="sex")
        vdb.eff <- set_effect(vdb.eff, simX, covar1="program")
        vdb.eff <- set_effect(vdb.eff, simX, covar1="smoke")
        vdb.eff
    
    # Run the basic model,
    # with a seed for the random number generator to obtain reproducibility:
        controla <- set_algorithm_saom(seed=44922)
        vdb.ans1  <- siena(data=vdb.data, effects=vdb.eff, control_algo=controla)
        vdb.ans1
        timetest.1 <- test_time(vdb.ans1)
        summary(timetest.1)
        plot(timetest.1)
    
    # Plots of the one step estimates and approximate standard errors are presented
    # alongside the diagnostic test results. Type
        ?test_time
    # for more information on how to use these tools.
    
    # The overall heterogeneity test shows strong time heterogeneity.
    
    ###############################################################################
    
    # We now explore how to deal with the finding of
    # time heterogeneity, which is one kind of lack of fit,
    # by allowing heterogeneity in some of the effects.
    # The aim is to achieve a well-fitting model for this data set.
    
    # From the plot, and also
    # the "Effect-wise joint significance tests" in summary(timetest.1),
    # we see that the outdegree and transitive triplets effects
    # seem to have the greatest time heterogeneity.
    # First add heterogeneity to the outdegree effect,
    # since this is basic to everything:
    
        vdb.eff2 <- includeTimeDummy(vdb.eff, density, timeDummy="all")
        vdb.ans2  <- siena(data=vdb.data, effects=vdb.eff2, control_algo=controla)
        vdb.ans2
        timetest.2 <- test_time(vdb.ans2)
        summary(timetest.2)
        plot(timetest.2)
        plot(timetest.2, effects=3:5)
    
    # We see that the p-value for time homogeneity
    # has increased from p < 0.0001 to p = 0.0180.
    
    # Two of the  individual dummy variables for time are significant.
    # The transitive triplets effect has the highest chi-squared value
    # (although this may differ depending on the random simulations)
    # and therefore heterogeneity is added to this effect:
    
        vdb.eff3 <- includeTimeDummy(vdb.eff2, transTrip, timeDummy="all")
        vdb.ans3  <- siena(data=vdb.data, effects=vdb.eff3, control_algo=controla,
                                prevAns=vdb.ans2)
        vdb.ans3
        timetest.3 <- test_time(vdb.ans3)
        summary(timetest.3)
    
    # Now the p-value for overall time heterogeneity has become larger
    # and the chi-squared value correspondingly,
    # and it is no more significant (p=0.0934, to be rounded to p=0.09).
    # This model shows no time heterogeneity any more in the overall test.
    
    ###############################################################################
    # As an alternative to the function includeTimeDummy,                         #
    # you can define time dummies yourself directly, with identical results.      #
    ###############################################################################
    
    # For this data set with 32 actors and 5 waves, i.e., 4 periods,
    # we need 3 dummy variables.
    # These will be time-changing actor covariates.
    # Dummy variables are defined by the following 32*4 matrices:
    
        dum2 <- matrix(c(0, 1, 0, 0), nrow=32, ncol=4, byrow=TRUE)
        dum3 <- matrix(c(0, 0, 1, 0), nrow=32, ncol=4, byrow=TRUE)
        dum4 <- matrix(c(0, 0, 0, 1), nrow=32, ncol=4, byrow=TRUE)
    
        time2 <- as_covariate_rsiena(dum2, type="monadic", center=FALSE)
        time3 <- as_covariate_rsiena(dum3, type="monadic", center=FALSE)
        time4 <- as_covariate_rsiena(dum4, type="monadic", center=FALSE)
    
    # With "center = FALSE", we obtain
    # that the main effects (without effects of these dummy variables)
    # refer to the first period.
    
    # Define the extended data set:
        (vdb.tdata <- make_data_rsiena(friends,sex,program,smoke,time2,time3,time4))
        vdb.teff <- make_specification(vdb.tdata)
    
    # The same model specification as above:
        vdb.teff <- set_effect(vdb.teff, list(transTrip, transRecTrip))
        vdb.teff <- set_effect(vdb.teff, list(egoX, altX, simX), covar1="sex")
        vdb.teff <- set_effect(vdb.teff, simX, covar1="program")
        vdb.teff <- set_effect(vdb.teff, simX, covar1="smoke")
        vdb.teff
    
    # To represent the time heterogeneity in the outdegree effect,
    # we include the egoX effect of the time dummies:
        vdb.teff2 <- set_effect(vdb.teff, egoX, covar1="time2")
        vdb.teff2 <- set_effect(vdb.teff2, egoX, covar1="time3")
        vdb.teff2 <- set_effect(vdb.teff2, egoX, covar1="time4")
    # To estimate this, we can use prevAns=vdb.ans even though this was obtained
    # for a different data set:
        vdb.tans2  <- siena(data=vdb.tdata, effects=vdb.teff2,
                            control_algo=controla, prevAns=vdb.ans1)
        vdb.tans2
    # Comparison of the estimates:
        round( cbind(coef(vdb.tans2), coef(vdb.ans2)), 3)
    # These are almost the same (up to the precision of the estimation algorithm)
    # except for the first,
    # because the covariates are defined non-centered.
    
        timetest.t2 <- test_time(vdb.tans2)
    # This gives a warning but this does not matter.
        summary(timetest.t2)
        plot(timetest.t2)
        plot(timetest.2, effects=3:5)
    
    # The p-value for time homogeneity now is p = 0.0104
    # (the difference again is due the precision of the estimation algorithm).
    
        vdb.teff3 <- set_interaction(vdb.teff2, list(transTrip, egoX), covar1=c("", "time2"))
        vdb.teff3 <- set_interaction(vdb.teff3, list(transTrip, egoX), covar1=c("", "time3"))
        vdb.teff3 <- set_interaction(vdb.teff3, list(transTrip, egoX), covar1=c("", "time4"))
        vdb.tans3  <- siena(data=vdb.tdata, effects=vdb.teff3, control_algo=controla,
                            prevAns=vdb.tans2)
        vdb.tans3
        timetest.t3 <- test_time(vdb.tans3)
        summary(timetest.t3)
    
    # The order of the effects is different, but the parameter estimates
    # again are almost the same as for vdb.ans3.
    
    ###############################################################################
    
    # Next we explore how to deal with the time heterogeneity
    # by using the information in the period-wise tests.
    # Look at the "Period-wise joint significance tests" in
        summary(timetest.1)
    # This result for the first model vdb.ans1
    # has strongly significant values for periods 1 and 4.
    # This shows that these two periods differ significantly from the other three,
    # if it would be assumed that the other three are homogeneous.
    # Let us first drop wave 5 and obtain 3 periods.
    
        friends1234 <- as_dependent_rsiena(array(c(vdb.w1,vdb.w2,vdb.w3,vdb.w4),
                           dim=c(32, 32, 4)))
        dum2 <- matrix(c(0, 1, 0), nrow=32, ncol=3, byrow=TRUE)
        dum3 <- matrix(c(0, 0, 1), nrow=32, ncol=3, byrow=TRUE)
        time2A <- as_covariate_rsiena(dum2, type="monadic", center=FALSE)
        time3A <- as_covariate_rsiena(dum3, type="monadic", center=FALSE)
        vdb.data1234 <- make_data_rsiena(friends1234,sex,program,smoke,
                                        time2=time2A,time3=time3A)
        vdb.eff1234 <- make_specification(vdb.data1234)
    
    # Model specification:
        vdb.eff1234 <- set_effect(vdb.eff1234, list(transTrip, transRecTrip))
        vdb.eff1234 <- set_effect(vdb.eff1234, list(egoX, altX, simX), covar1="sex")
        vdb.eff1234 <- set_effect(vdb.eff1234, simX, covar1="program")
        vdb.eff1234 <- set_effect(vdb.eff1234, simX, covar1="smoke")
        vdb.eff1234
    
    # Run the basic model:
        vdb.ans1234_1  <- siena(data=vdb.data1234, effects=vdb.eff1234,
                                control_algo=controla)
        vdb.ans1234_1
    
    # Do the timetest:
        timetest.1234_1 <- test_time(vdb.ans1234_1)
        summary(timetest.1234_1)
    
    # The result shows no time heterogeneity for waves 1-2-3-4 (rounded p=0.12).
    # Now let us see what happens if we drop the first instead of the last wave:
    
        friends2345 <- as_dependent_rsiena(array(c(vdb.w2,vdb.w3,vdb.w4,vdb.w5),
                       dim=c(32, 32, 4)))
        vdb.data2345 <- make_data_rsiena(friends2345,sex,program,smoke,
                                        time3=time2A,time4=time3A)
        vdb.eff2345 <- make_specification(vdb.data2345)
    # Note that we can use the 32*3 matrices used for time2A and time3A
    # now to refer to the periods called 3 and 4 foer the original data set.
    
        vdb.eff2345 <- set_effect(vdb.eff2345, list(transTrip, transRecTrip))
        vdb.eff2345 <- set_effect(vdb.eff2345, list(egoX, altX, simX), covar1="sex")
        vdb.eff2345 <- set_effect(vdb.eff2345, simX, covar1="program")
        vdb.eff2345 <- set_effect(vdb.eff2345, simX, covar1="smoke")
        vdb.eff2345
    
    # Run the basic model:
        vdb.ans2345_1  <- siena(data=vdb.data2345, effects=vdb.eff2345,
                                control_algo=controla)
        vdb.ans2345_1
    
    # Do the timetest:
        timetest.2345_1 <- test_time(vdb.ans2345_1)
        summary(timetest.2345_1)
    
    # The result shows time heterogeneity for waves 2-3-4-5( p=0.0015).
    
    # Dropping waves at the start or the end of the study is usually
    # a more satisfactory way of dealing with time heterogeneity
    # than letting effects become heterogeneous;
    # therefore the best summary conclusion here is that waves 1-2-3-4
    # do not deviate significantly from time homogeneity.
    
    ###############################################################################
    