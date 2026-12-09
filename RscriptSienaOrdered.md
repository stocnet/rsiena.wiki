    ###################   RscriptSienaOrdered.R  ###################################
    ################################################################################
    # This is a script illustrating an ordered dependent networks for RSiena.
    # See Chapter 20, "Valued Networks", in
    # Snijders, T.A.B., and Steglich, C., 
    # "Stochastic Actor-Oriented Models for Longitudinal Networks"
    # Cambridge University Press, 2027.
    #
    # Written by Tom A.B. Snijders
    # Version December 9, 2026.
    ################################################################################
    ################################################################################
    
    
    # Read the van de Bunt data.
    # This data set is described in Section 2.3.1 of Snijders & Steglich (2027).
    # You may read the data outside of R, but from within R the following may work:
    
    
    download.file("https://www.stats.ox.ac.uk/~snijders/siena/vdBunt_data.zip",
                                                            destfile='vdb.zip')
    unzip('vdb.zip')
    
        vdb.w0 <- as.matrix(read.table("VRND32T0.DAT"))
        vdb.w1 <- as.matrix(read.table("VRND32T1.DAT"))
        vdb.w2 <- as.matrix(read.table("VRND32T2.DAT"))
        vdb.w3 <- as.matrix(read.table("VRND32T3.DAT"))
        vdb.w4 <- as.matrix(read.table("VRND32T4.DAT"))
        vdb.w5 <- as.matrix(read.table("VRND32T5.DAT"))
        vdb.w6 <- as.matrix(read.table("VRND32T6.DAT"))
        vdb.attr <- as.matrix(read.table("VARS.DAT"))
    
    # Recode 6 and 9 to missing.
    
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
    
    # Networks with ordered values for the ties are represented
    # in RSiena by using with different dichotomizations of the
    # valued networks.
    # This leads to multiple dependent networks
    # that satisfy order relations.
    # The network constructed now has tie values 0, 1, 2, 3.
    # The "friendly relation" with values {1, 2, 3}
    # is obtained by recoding:
    
        vdb.w0.th3 <- vdb.w0
        vdb.w1.th3 <- vdb.w1
        vdb.w2.th3 <- vdb.w2
        vdb.w3.th3 <- vdb.w3
        vdb.w4.th3 <- vdb.w4
        vdb.w5.th3 <- vdb.w5
        vdb.w6.th3 <- vdb.w6
        vdb.w0.th3[vdb.w0 %in% c(1,2,3)] <- 1
        vdb.w1.th3[vdb.w1 %in% c(1,2,3)] <- 1
        vdb.w2.th3[vdb.w2 %in% c(1,2,3)] <- 1
        vdb.w3.th3[vdb.w3 %in% c(1,2,3)] <- 1
        vdb.w4.th3[vdb.w4 %in% c(1,2,3)] <- 1
        vdb.w5.th3[vdb.w5 %in% c(1,2,3)] <- 1
        vdb.w6.th3[vdb.w6 %in% c(1,2,3)] <- 1
    
    # The "friend" relation for values {1, 2} by recoding:
    
        vdb.w0.th2 <- vdb.w0.th3
        vdb.w1.th2 <- vdb.w1.th3
        vdb.w2.th2 <- vdb.w2.th3
        vdb.w3.th2 <- vdb.w3.th3
        vdb.w4.th2 <- vdb.w4.th3
        vdb.w5.th2 <- vdb.w5.th3
        vdb.w6.th2 <- vdb.w6.th3
    
        vdb.w0.th2[vdb.w0 == 3] <- 0
        vdb.w1.th2[vdb.w1 == 3] <- 0
        vdb.w2.th2[vdb.w2 == 3] <- 0
        vdb.w3.th2[vdb.w3 == 3] <- 0
        vdb.w4.th2[vdb.w4 == 3] <- 0
        vdb.w5.th2[vdb.w5 == 3] <- 0
        vdb.w6.th2[vdb.w6 == 3] <- 0
    
    # We do not use the "close friend" relation here, because there are
    # very few threshold crossings between values 1 and 2.
    # This can be checked by the write_report for this relation.
    #
    # We use waves 2-5.
    # (Using waves 2-4 leads to a reciprocity effect for the
    # friendly/friend threshold with a large standard error;
    # there is evidence for reciprocity, but the parameter estimate
    # is not very well determined by the data.)
    
        library(RSiena)
        friendly2345 <- as_dependent_rsiena(
                        array(c(vdb.w2.th3, vdb.w3.th3, vdb.w4.th3, vdb.w5.th3),
                        dim=c(32, 32, 4)))
        friends2345  <- as_dependent_rsiena(
                        array(c(vdb.w2.th2 ,vdb.w3.th2, vdb.w4.th2, vdb.w5.th2),
                        dim=c(32, 32, 4)))
    
    # Attributes:
        sex          <- as_covariate_rsiena(vdb.attr[,1])
        program      <- as_covariate_rsiena(vdb.attr[,2])
        smoke        <- as_covariate_rsiena(vdb.attr[,3])
    
    # Data set and effects:
        vdb.ordered2345 <- make_data_rsiena(friendly2345, friends2345,
                           sex, program, smoke)
        ordered2345.eff <- make_specification(vdb.ordered2345)
        write_report(vdb.ordered2345, outputName="vdb_ordered")
        vdb.ordered2345
        attributes(vdb.ordered2345)
    # This mentions
    # " Network friendly2345 is higher than network friends2345"
    # as confirmation that there is an order between these two networks.
    # This is also reported by
    attr(vdb.ordered2345, "higher")
    # For turning off the option that this order relation be respected
    # in the simulations, you could set this attribute to rep(FALSE, 4).
    # But this is not what we do now.
    
    # Let us first try the model with only reciprocity.
    
    # For these more complicated models,
    # the automatic starting values for parameter estimates
    # are not always realistic.
    # Therefore, for this very basic model,
    # we calculate the estimates and put them in the effects object.
    # Put the estimates as starting values in the effects object.
    alg_alg <- set_algorithm_saom(cond=FALSE, seed=6339)
    (ans1 <- siena(data=vdb.ordered2345, effects=ordered2345.eff,
                   control_algo=alg_alg))
    
    # Put the estimates as starting values in the effects object:
    ordered2345.eff <- update_theta(ordered2345.eff, ans1)
    
    # Further effects require to specify the dependent variable
    # by the depvar parameter to indicate the dependent variable.
    
    ordered2345.eff <- set_effect(ordered2345.eff, list(transTrip, cycle3),
                 depvar="friendly2345")
    ordered2345.eff <- set_effect(ordered2345.eff, list(egoX, altX, simX),
                 depvar="friendly2345", covar1="sex")
    ordered2345.eff <- set_effect(ordered2345.eff, simX, depvar="friendly2345",
                 covar1="program")
    ordered2345.eff <- set_effect(ordered2345.eff, simX, depvar="friendly2345",
                 covar1="smoke")
    
    ordered2345.eff <- set_effect(ordered2345.eff, list(transTrip, cycle3),
                 depvar="friends2345")
    ordered2345.eff <- set_effect(ordered2345.eff, list(egoX, altX, simX),
                 depvar="friends2345", covar1="sex")
    ordered2345.eff <- set_effect(ordered2345.eff, simX, depvar="friends2345",
                 covar1="program")
    ordered2345.eff <- set_effect(ordered2345.eff, simX, depvar="friends2345",
                 covar1="smoke")
    ordered2345.eff
    
    ans2 <- siena(data=vdb.ordered2345, effects=ordered2345.eff,
                  control_algo=alg_alg)
    ans2
    
    # Again, put estimated values in the effects object.
    
    ordered2345.eff <- update_theta(ordered2345.eff, ans2)
    ordered2345.eff
    
    # Fix some of the non-significant parameters to 0 and test them.
    
    ordered2345.eff <- set_effect(ordered2345.eff, egoX, depvar="friendly2345",
                 covar1="sex", fix=TRUE, test=TRUE)
    ordered2345.eff <- set_effect(ordered2345.eff, altX, depvar="friendly2345",
                 covar1="sex", fix=TRUE, test=TRUE)
    ordered2345.eff <- set_effect(ordered2345.eff, simX, depvar="friendly2345",
                 covar1="sex", fix=TRUE, test=TRUE)
    ordered2345.eff <- set_effect(ordered2345.eff, simX, depvar="friends2345",
                 covar1="program", fix=TRUE, test=TRUE)
    ordered2345.eff
    
    # Note that the values for the fixed parameters by default return to 0.
    # You can check this by looking at
    ?set_effect
    # where you see that the "usage" says "initialValue = 0",
    # and above we did not give a value for "initialValue"
    # in the call of set_effect.
    
    (ans3       <- siena(data=vdb.ordered2345, effects=ordered2345.eff,
                 control_algo=alg_alg, returnDeps=TRUE))
    # The score-type test is non-significant.
    test_parameter(ans3, method="score")
    # Also individually, all fixed parameters are non-significant:
    for (i in  which(ans3$requestedEffects$test))
    {
       print(test_parameter(ans3, method="score", tested=i))
    }
    
    # Test goodness of fit
    # The "levls" parameter is adapted to the indegrees and outdegrees
    # occurring in the networks.
    
    gofa_in <- test_gof(ans3, IndegreeDistribution, levls=c(0:10),
                cumulative=TRUE, varName= "friendly2345")
    plot(gofa_in)
    gofb_in <- test_gof(ans3, IndegreeDistribution, levls=1:7,
                cumulative=FALSE, varName= "friends2345")
    plot(gofb_in)
    gofa_out <- test_gof(ans3, OutdegreeDistribution, levls=c(0:10, 15),
                cumulative=TRUE, varName= "friendly2345")
    plot(gofa_out)
    gofb_out <- test_gof(ans3, OutdegreeDistribution, levls=1:9,
                cumulative=FALSE, varName= "friends2345")
    plot(gofb_out)
    gofa_tc <- test_gof(ans3, TriadCensus, varName= "friendly2345")
    plot(gofa_tc, center=TRUE, scale=TRUE)
    gofb_tc <- test_gof(ans3, TriadCensus, varName= "friends2345")
    plot(gofb_tc, center=TRUE, scale=TRUE)
    
    ################################################################################
    
    # The model specification uses cycle3 instead of transRecTrip,
    # and lacks outAct, inPop, outPop or inAct, and reciAct.
    # Let us try and modify. Start with transRecTrip, inPop, outAct.
    
    ordered2345.eff2 <- set_effect(ordered2345.eff, cycle3, include=FALSE,
                 depvar="friendly2345")
    ordered2345.eff2 <- set_effect(ordered2345.eff2, cycle3, include=FALSE,
                 depvar="friends2345")
    ordered2345.eff2 <- set_effect(ordered2345.eff2, transRecTrip,
                 depvar="friendly2345")
    ordered2345.eff2 <- set_effect(ordered2345.eff2, transRecTrip,
                 depvar="friends2345")
    ordered2345.eff2 <- set_effect(ordered2345.eff2, list(outAct, inPop),
                 depvar="friendly2345")
    ordered2345.eff2 <- set_effect(ordered2345.eff2, list(outAct, inPop),
                 depvar="friends2345")
    
    (ans4       <- siena(data=vdb.ordered2345, effects=ordered2345.eff2,
                 control_algo=alg_alg, returnDeps=TRUE))
    
    gof4a_in <- test_gof(ans4, IndegreeDistribution, levls=c(0:10),
                cumulative=TRUE, varName= "friendly2345")
    plot(gof4a_in)
    gof4b_in <- test_gof(ans4, IndegreeDistribution, levls=1:7,
                cumulative=FALSE, varName= "friends2345")
    plot(gof4b_in)
    gof4a_out <- test_gof(ans4, OutdegreeDistribution, levls=c(0:10, 15),
                cumulative=TRUE, varName= "friendly2345")
    plot(gof4a_out)
    gof4b_out <- test_gof(ans4, OutdegreeDistribution, levls=1:9,
                cumulative=FALSE, varName= "friends2345")
    plot(gof4b_out)
    gof4a_tc <- test_gof(ans4, TriadCensus, varName= "friendly2345")
    plot(gof4a_tc, center=TRUE, scale=TRUE)
    gof4b_tc <- test_gof(ans4, TriadCensus, varName= "friends2345")
    plot(gof4b_tc, center=TRUE, scale=TRUE)
    
    # The fit has become worse!
    ordered2345.eff3 <- set_effect(ordered2345.eff2, list(reciAct, outPop),
                 depvar="friendly2345")
    ordered2345.eff3 <- set_effect(ordered2345.eff3,  list(reciAct, outPop),
                 depvar="friends2345")
    
    (ans5       <- siena(data=vdb.ordered2345, effects=ordered2345.eff3,
                 control_algo=alg_alg, returnDeps=TRUE, prevAns=ans4))
    
    gof5a_in <- test_gof(ans5, IndegreeDistribution, levls=c(0:10),
                cumulative=TRUE, varName= "friendly2345")
    plot(gof5a_in)
    gof5b_in <- test_gof(ans5, IndegreeDistribution, levls=1:7,
                cumulative=FALSE, varName= "friends2345")
    plot(gof5b_in)
    gof5a_out <- test_gof(ans5, OutdegreeDistribution, levls=c(0:10, 15),
                cumulative=TRUE, varName= "friendly2345")
    plot(gof5a_out)
    gof5b_out <- test_gof(ans5, OutdegreeDistribution, levls=1:9,
                cumulative=FALSE, varName= "friends2345")
    plot(gof5b_out)
    gof5a_tc <- test_gof(ans5, TriadCensus, varName= "friendly2345")
    plot(gof5a_tc, center=TRUE, scale=TRUE)
    gof5b_tc <- test_gof(ans5, TriadCensus, varName= "friends2345")
    plot(gof5b_tc, center=TRUE, scale=TRUE)
    
    # Fit is OK now.
    ###############################################################################
    ###############################################################################
    
