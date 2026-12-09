    ################################################################################
    ###
    ### ---- RscriptSienaSymmetric.R: a script for analyzing symmetric networks
    ###
    ###                         version December 8, 2026
    ###
    ### This script gives a bare-bones demonstration
    ### of using RSiena for nondirected networks.
    ###
    ### The model is presented in Chapter 18, "Non-directed Networks", of 
    ### Snijders, T.A.B., and Steglich, C., 
    ### "Stochastic Actor-Oriented Models for Longitudinal Networks"
    ### Cambridge University Press, 2027.
    ###
    ################################################################################
    
    library(RSiena)
    
    # input data; for a description see the data page of the Siena website and
    ?s50
    # The data used here are internal to RSiena.
    
    friend.data.w1 <- s501
    friend.data.w2 <- s502
    friend.data.w3 <- s503
    drink <- s50a
    smoke <- s50s
    
    # These networks are not symmetric; we shall symmetrize them
    # just for the purpose of illustration.
    
    # Make a function that symmetrizes the network
    # requiring ties to be mutual
    sym.min <- function(x)
    {
    # Symmetrizing a square matrix by the minimum
       tx  <- t(x)
       return(pmin(x[],tx[]))
    }
    
    # check this function
    a <- matrix(c(1,2),4,4)
    a
    sym.min(a)
    
    friend.data.w1 <- sym.min(friend.data.w1)
    friend.data.w2 <- sym.min(friend.data.w2)
    friend.data.w3 <- sym.min(friend.data.w3)
    
    # Prepare data for RSiena.
    
    friendship <- as_dependent_rsiena(
                   array( c( friend.data.w1, friend.data.w2, friend.data.w3 ),
                          dim = c( 50, 50, 3 ) ) ) # create dependent variable
    smoke1  <- as_covariate_rsiena( smoke[ , 1 ] ) # create constant covariate
    alcohol <- as_covariate_rsiena(drink, type='monadic')
    
    # define data:
    mydata <- make_data_rsiena( friendship, smoke1, alcohol )
    # create effects structure:
    myeff <- make_specification( mydata )
    myeff <- set_effect(myeff, transTriads)
    write_report( mydata, outputName = 's50_sym' )# siena01 for reports
    
    # Which effects are available for the symmetric network?
    effectsDocumentation(myeff)
    
    ################################################################################
    
    # Run the model in the various different specifications:
    
    
    alg_alg <- set_algorithm_saom(seed=111)
    alg_model2 <- set_model_saom(modelType=c(friendship=2))
    alg_model3 <- set_model_saom(modelType=c(friendship=3))
    alg_model4 <- set_model_saom(modelType=c(friendship=4))
    alg_model5 <- set_model_saom(modelType=c(friendship=5))
    
    (ans  <- siena(data=mydata, effects=myeff, control_algo=alg_alg))
    (ans2  <- siena(data=mydata, effects=myeff, control_model=alg_model2,
                 control_algo=alg_alg))
    (ans3  <- siena(data=mydata, effects=myeff, control_model=alg_model3,
                 control_algo=alg_alg))
    (ans4  <- siena(data=mydata, effects=myeff, control_model=alg_model4,
                 control_algo=alg_alg))
    (ans5  <- siena(data=mydata, effects=myeff, control_model=alg_model5,
                 control_algo=alg_alg))
    
    # In some cases with modelType=5, the requirement of
    # agreement between both actors lead to a blockade and the
    # impossibility to achieve the observed number of transitive triads.
    # That is the case here.
    # Try another model specification:
    myeff2 <- set_effect(myeff, transTriads, include=FALSE)
    myeff2 <- set_effect(myeff2, gwesp)
    (ans5.2  <- siena(data=mydata, effects=myeff2, control_model=alg_model5,
                 control_algo=alg_alg))
    # This also does not converge.
    myeff3 <- set_effect(myeff, transTriads, include=FALSE)
    myeff3 <- set_effect(myeff3, balance)
    (ans5.3  <- siena(data=mydata, effects=myeff3, control_model=alg_model5,
                 control_algo=alg_alg))
    # This does converge.
    
    # There are some special effects for non-directed networks; see the manual.
    # For example, the analogue of inAct/inPop/outAct/outPop is degPlus:
    (myeff4 <- set_effect(myeff, degPlus))
    
    (ans.4  <- siena(data=mydata, effects=myeff4, control_algo=alg_alg))
    (ans2.4  <- siena(data=mydata, effects=myeff4, control_model=alg_model2,
                 control_algo=alg_alg))
    (ans3.4  <- siena(data=mydata, effects=myeff4, control_model=alg_model3,
                 control_algo=alg_alg))
    (ans4.4  <- siena(data=mydata, effects=myeff4, control_model=alg_model4,
                 control_algo=alg_alg))
    
    # For modeltype 3, initiative and reciprocal confirmation,
    # an offset can be added to the confirmation part:
    alg_model3.1 <- set_model_saom(modelType=c(friendship=3), Offset=c(friendship=1))
    (ans31.4  <- siena(data=mydata, effects=myeff4, control_model=alg_model3.1))
    # Very large offset values let confirmation have probability close to 1,
    # reducing this model to almost the forcing model:
    alg_model3.10 <- set_model_saom(modelType=c(friendship=3), Offset=c(friendship=10))
    (ans310.4  <- siena(data=mydata, effects=myeff4, control_model=alg_model3.10))
    
    # Some comparisons:
    combi234 <- combi_sienaFit(list(ans2.4, ans3.4, ans31.4, ans4.4))
    print(combi1234, tf=TRUE)
    
    ################################################################################