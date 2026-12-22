---
id: "test__uvm-smoke-test"
source_file: "systemverilog/test.snippets"
triggers: ["Test"]
description: "UVM Smoke Test"
category: systemverilog
ultisnips_flags: "rb"
author: "TBD9rain"
placeholders:
  - name: "SMOKETEST"
    tabstop: 1
    default: "SmokeTest"
  - name: "BASETEST"
    tabstop: 2
    default: "BaseTest"
  - name: "CFG"
    tabstop: 3
    default: "cfg"
---

```systemverilog
class {{SMOKETEST}} extends {{BASETEST}};

    `uvm_component_utils({{SMOKETEST}})

    function new(string name="{{SMOKETEST}}", uvm_component parent=null);
        super.new(name, parent);
    endfunction

    virtual function void build_phase(uvm_phase phase);
        super.build_phase(phase);

        //  bring-up only: the envs read these while they are built, after this point,
        //  and the monitors' non-empty checks keep the pass from being vacuous
        {{CFG}}.scb_en = 0;
        {{CFG}}.cov_en = 0;
        {{CFG}}.fault_inject_en = 0;
    endfunction
endclass
```
