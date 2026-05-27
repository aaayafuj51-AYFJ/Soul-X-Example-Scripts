# Soul-X-Example-Scripts
This kind of script only can work when you install Soul-X.
```
# =========================================================
# SCRATCH.SX ADVANCED MODULE EXPANSION LAYER
# type: terminal
# Created: 2026-05-09 14:33
# =========================================================

son-lucifer sys
son-lucifer allm-5.2
son-lucifer allm-X.6 aetu 'from' ALLM
son-lucifer soul-x.kernel
son-lucifer memory
son-lucifer runtime


# =========================================================
# MODULE RESOLUTION ENGINE
# =========================================================

net.modules {

    registry [

        "soul"
        "allm"
        "seeme-x"
    ]

    resolver.start {

        get("aetu")

        if aetu == true {

            load.large.brain.modules
            load.ai.assistant.pack
        }

        if aetu == false {

            fallback.basic.runtime
        }
    }
}


# =========================================================
# INPUT SELECTION LAYER
# =========================================================

net.input {

    display.menu """
    [1] CORE AI SYSTEM
    [2] ALLM MODULES
    [3] SEEME-X ASSISTANT
    """

    file.read net.get("Which one of them? : ")

    selection.validate {

        if input == "1" {
            net.route "core.ai"
        }

        if input == "2" {
            net.route "allm.modules"
        }

        if input == "3" {
            net.route "seeme.x"
        }
    }
}


# =========================================================
# AI INSTALLATION ENGINE
# =========================================================

net.ai {

    get("install ai modules")

    ai.packages [

        "Large_Brain"
        "allm-5.2"
        "allm-X.6"
        "SeeMe-X"
    ]

    install.sequence {

        for module in ai.packages {

            download module
            verify module
            register module
        }
    }

    if install.status == "complete" {

        get("AI INSTALLATION SUCCESS")
    } else {

        get("INSTALLATION FAILED")
    }
}


# =========================================================
# MAIN CONTROL FLOW (YES / NO SYSTEM)
# =========================================================

net.main {

    get("Start system execution?")

    if net.get == "Yes" {

        runtime.state "START"
        get("This have permission (install) start")
    }

    if net.get == "No" {

        runtime.state "STOP"
        get("This not have respond (failed) close")
        exit
    }
}


# =========================================================
# OWNER CONTROL SYSTEM
# =========================================================

owner.system {

    owner.id "aaayafuj"

    verify {

        ne.get("is that true")

        if answer == "Yes" {

            system.state "TRUE"
            get("accept")
        }

        if answer == "No" {

            system.state "FALSE"
            get("fail")
        }
    }
}


# =========================================================
# MODEL CALL ENGINE
# =========================================================

net.call {

    get"call" [1] (soul)
    get"call" [2] (allm)
    get"call" [3] (seeme-x)

    router {

        main(0) # starter "soul-x"

        read.get
        get("1, 2, 3 options of it")
    }
}


# =========================================================
# SYSTEM ENTRY POINT
# =========================================================

call main()

sys.info
runtime.check
memory.sync
```
