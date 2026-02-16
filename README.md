# RSB_-Auto-Create-of-Schedule-Delivery-Lines
Auto Create of Schedule Delivery Lines

Classes 

class ZAUTOCREATIONSCHEDULELINES definition
  public
  final
  create public .

public section.

  class-methods AUTOCREATE_SCHEDULELINES .
protected section.
private section.
ENDCLASS.



CLASS ZAUTOCREATIONSCHEDULELINES IMPLEMENTATION.


  METHOD autocreate_schedulelines.

    TYPES: tt_autocr       TYPE TABLE FOR CREATE zr_pp_autocr_schdl.


    TYPES: BEGIN OF ty_final_schedule,
             purchaseorder     TYPE ebeln,
             po_item           TYPE ebelp,
             sched_line        TYPE etenr,        "can be blank for new
             delivery_date     TYPE datum,    "or DATS
             quantity          TYPE menge_d,
             vendor            TYPE lifnr,
             quota_arrangement TYPE qunum,
             quota_arr_item    TYPE qupos,
             materiala         TYPE matnr,
             materialb         TYPE matnr,
             plant             TYPE werks_d,
           END OF ty_final_schedule.

    DATA: lt_final_schedule TYPE STANDARD TABLE OF ty_final_schedule,
          ls_final_schedule TYPE ty_final_schedule.

    TYPES: BEGIN OF ty_pr_creation,
             materiala        TYPE matnr,
             materialb        TYPE matnr,
             plant            TYPE werks_d,
             quotano          TYPE qunum,
             quotaitem        TYPE qupos,
             quantity         TYPE menge_d,
             deliv_date       TYPE dats,
             pur_group        TYPE ekgrp,
             doc_type         TYPE bsart,
             desiredvendor    TYPE lifnr,
             index            TYPE char30,
             sigmanestprogram TYPE char40,
           END OF ty_pr_creation.

    DATA: lt_pr_creation TYPE STANDARD TABLE OF ty_pr_creation,
          ls_pr_creation TYPE ty_pr_creation.

    TYPES: BEGIN OF ty_returnmsgs,
             client                     TYPE sy-mandt,
             uuid                       TYPE sysuuid_x16,
             ud_by                      TYPE sy-uname,
             materiala                  TYPE matnr,
             materialb                  TYPE matnr,
             plant                      TYPE werks_d,
             type                       TYPE sy-msgty,
             message                    TYPE char220,
             poschedleno                TYPE ebeln,
             prnumber                   TYPE ebeln,
             deliverydate               TYPE budat,
             createdby                  TYPE abp_creation_user,
             createdat                  TYPE abp_creation_tstmpl,
             localinstancelastchangedat TYPE abp_locinst_lastchange_tstmpl,
             lastchangedat              TYPE abp_lastchange_tstmpl,
           END OF ty_returnmsgs.


    DATA: lt_return_data TYPE  tt_autocr , "ty_returnmsgs,
          ls_return_data TYPE ty_returnmsgs.


*
    TYPES: BEGIN OF ty_prdata,
             index         TYPE i,
             materiala     TYPE matnr,
             materialb     TYPE matnr,
             plant         TYPE werks_d,
             deliverydate  TYPE datum,
             pr_qty        TYPE labst,
             sigmanestprog TYPE char40,
           END OF ty_prdata.

    DATA lt_pr_cr TYPE STANDARD TABLE OF ty_prdata.

    TYPES: BEGIN OF ty_stockdata,
             material            TYPE matnr,      "Material number
*             materialb            TYPE matnr,      "Material number
             plant               TYPE werks_d,    "Plant
             unrestricmatnra     TYPE labst,      "Unrestricted stock A
             qualityinspecmatnra TYPE insme,      "Quality inspection stock A
             unrestricmatnrb     TYPE labst,      "Unrestricted stock B
             qualityinspecmatnrb TYPE insme,      "Quality inspection stock B
             totalavailablestock TYPE labst,      "Total available stock
             unrestricted        TYPE labst,
             requiredquantity    TYPE labst,
             safetystock         TYPE eisbe,
           END OF ty_stockdata.

    DATA : lt_stockdata TYPE STANDARD TABLE OF ty_stockdata.
    DATA : ls_stockdata TYPE ty_stockdata.

    TYPES: BEGIN OF ty_vendor_balance,
             material      TYPE matnr,
             materialb     TYPE matnr,
             plant         TYPE werks,
             remaing_qty   TYPE insme,
             quota_qty     TYPE insme,
             allocate_qty  TYPE insme,
             quota_percent TYPE quote,
             vendor        TYPE lifnr,
             po_no         TYPE ebeln,
             po_item       TYPE ebelp,
             po_balance    TYPE insme,
             delivery_date TYPE datum,
           END OF ty_vendor_balance.

    DATA: lt_vendor_balance TYPE TABLE OF ty_vendor_balance.

    TYPES: BEGIN OF ty_vendor_bal,
             index          TYPE i,
             material       TYPE matnr,
             materialb      TYPE matnr,
             plant          TYPE werks,
             remaing_qty    TYPE insme,
             quota_qty      TYPE insme,
             allocate_qty   TYPE insme,
             quota_percent  TYPE quote,
             vendor         TYPE lifnr,
             po_no          TYPE ebeln,
             po_item        TYPE ebelp,
             po_balance     TYPE insme,
             delivery_date  TYPE datum,
             sigmanest_prog TYPE char40,
           END OF ty_vendor_bal.
    DATA : lt_vendor_index  TYPE TABLE OF ty_vendor_bal.


    TYPES: BEGIN OF ty_vendor_redistribution,
             index         TYPE i,
             material      TYPE matnr,
             plant         TYPE werks,
             remaing_qty   TYPE insme,
             quota_qty     TYPE insme,
             allocate_qty  TYPE insme,
             quota_percent TYPE quote,
             vendor        TYPE lifnr,
             po_no         TYPE ebeln,
             po_item       TYPE ebelp,
             po_balance    TYPE insme,
             delivery_date TYPE datum,
           END OF ty_vendor_redistribution.


    DATA : lt_vendor_redistribution TYPE TABLE OF ty_vendor_redistribution,
           ls_vendor_redistribution TYPE ty_vendor_redistribution.


    TYPES: BEGIN OF ty_grn_data,
             grn_mata              TYPE matnr,              " sigmanestmatnr~materiala
             grn_matb              TYPE matnr,              " sigmanestmatnr~materialb
             sigmanestprogram      TYPE zsigmanest_head-zsigmanest_prgm,             " sigmanestmatnr~sigmanstpgrm
             plant                 TYPE werks_d,            " sigmanestmatnr~plant
             sigmadeliverydate     TYPE dats,               " sigmanestmatnr~sigmadeliverydate

             sourcematnr           TYPE matnr,              " sourcelist~matnr
             sourceplant           TYPE werks_d,            " sourcelist~werks
             sourceord             TYPE eord-zeord,              " sourcelist~zeord
             sourcesupplier        TYPE lifnr,              " sourcelist~lifnr
             sourcepono            TYPE ebeln,              " sourcelist~ebeln
             sourcepoitem          TYPE ebelp,              " sourcelist~ebelp
             validfrom             TYPE dats,               " sourcelist~vdatu
             validto               TYPE dats,               " sourcelist~bdatu

             quotapercentage       TYPE equp-quote,         " equp~quote (adjust if not same type)
             quotaarragementitem   TYPE equp-qupos,         " equp~qupos
             quotaarragementnumber TYPE equp-qunum,         " equp~qunum
             quotasupplier         TYPE lifnr,              " equp~lifnr

             openquantity          TYPE ekpo-menge,         " (target - ordered)
             schedulepo            TYPE ebeln,              " eket~ebeln
             schedulepoitem        TYPE ebelp,              " eket~ebelp
             schedulelines         TYPE etenr,              " eket~etenr
             scheduledqty          TYPE eket-menge,         " eket~menge
             targetquantity        TYPE i_purchasingdocumentitem-targetquantity, " ekpo~targetquantity
           END OF ty_grn_data.

    DATA: final_records           TYPE STANDARD TABLE OF ty_grn_data,
          final_scheduleagreement TYPE ty_grn_data.





    BREAK ntt_abap6.
    SELECT FROM zsigmanest_head   AS sigmanestheader
      INNER JOIN zgrn_mat_map     AS grnmat
      ON grnmat~materialb   = sigmanestheader~zmatnr
      AND grnmat~plant    = sigmanestheader~zwerks
      LEFT OUTER JOIN mard        AS marda
      ON marda~matnr     =   grnmat~materiala
      AND marda~werks    =  grnmat~plant

      LEFT OUTER JOIN mchb   AS mchba
      ON mchba~matnr   =  grnmat~materiala
      AND mchba~werks  =  grnmat~plant

*      and mard~matnr   =  grnmat~materialb
      LEFT OUTER JOIN mard  AS mardb
      ON mardb~matnr    = grnmat~materialb
      AND mardb~werks     = grnmat~plant
      LEFT OUTER JOIN marc AS marc
      ON marc~matnr   = grnmat~materialb
      AND marc~werks   = grnmat~plant
      LEFT OUTER JOIN eord   AS eord
      ON eord~matnr   =  grnmat~materiala
      AND eord~werks   = grnmat~plant
*      AND sigmanestheader~zprodaet BETWEEN eord~vdatu AND eord~bdatu


FIELDS
       sigmanestheader~sys_id                     AS uuid,
       sigmanestheader~zreqid                     AS reqid,
       sigmanestheader~zsigmanest_prgm            AS sigmanstpgrm,
       sigmanestheader~zwerks                     AS sigmaplant,
       sigmanestheader~zplnbez                    AS sigmamainmatnr,
       sigmanestheader~zmatnr                     AS sigmamaterial,
       sigmanestheader~zlabst                     AS sigmarequiredqty,
       sigmanestheader~zprodaet                   AS sigmadeliverydate,
       sigmanestheader~zstatus                    AS status,
       sigmanestheader~z_pr                       AS prindicator,
       grnmat~materiala                           AS materiala,
       grnmat~materialb                           AS materialb,
       grnmat~plant                               AS plant,
********************************************************************************
**       marda~labst                                AS unrestrictedaa,
**       marda~insme                                AS qualityinspectionaa,
**       marda~matnr                                AS mardmatnra,
**       marda~werks                                AS planta,
**       marda~lgort                                AS storageloca,
*************************************************************************************
       mardb~werks                                AS plantb,
       mardb~lgort                                AS storagelocb,
       mardb~labst                                AS unrestrictedb,
       mardb~insme                                AS qualityinspectionb,
       mardb~matnr                                AS mardmatnrb,
       marc~matnr                                 AS marcmatnr,
       marc~werks                                 AS marcplant,
       marc~eisbe                                 AS safetystockmaterialb,
       mchba~matnr                                AS mchbmatnra,
       mchba~werks                                AS mchbplanta,
       mchba~lgort                                AS mchbstorageloca,
       mchba~charg                                AS mchbcharga,
       mchba~clabs                                AS unrestricteda,
       mchba~cinsm                                AS qualityinspectiona,
       eord~vdatu                                 AS validfrm,
       eord~bdatu                                 AS valdto




       WHERE ( sigmanestheader~zstatus  =  'Plan'
       OR sigmanestheader~zstatus    =  'Manual Plan' )
       AND sigmanestheader~zin_process  <> 'X'
       AND sigmanestheader~z_pr  <> 'X'
       INTO TABLE @DATA(sigmanestreqqty).

*DELETE sigmanestreqqty WHERE sigmadeliverydate is INITIAL.

    DATA(sigmanest_temp)  = sigmanestreqqty[].



    BREAK ntt_abap6.
**    SORT sigmanest_temp BY  mchbmatnra  mardmatnrb mchbplanta plantb .    "mardmatnra  planta                               " sigmadeliverydate .
**    DELETE ADJACENT DUPLICATES FROM sigmanest_temp   COMPARING mchbmatnra  mardmatnrb mchbplanta plantb.   "mardmatnra  planta   " sigmadeliverydate.

    SORT sigmanest_temp BY  materialb materiala plant . "sigmanstpgrm .    "mardmatnra  planta                               " sigmadeliverydate .
    DELETE ADJACENT DUPLICATES FROM sigmanest_temp   COMPARING materialb materiala plant . "sigmanstpgrm.   "mardmatnra  planta   " sigmadeliverydate.


    DATA(sigma_unreststock)  = sigmanestreqqty[].
    SORT sigma_unreststock  BY sigmanstpgrm sigmaplant sigmamaterial.
    DELETE ADJACENT DUPLICATES FROM sigma_unreststock COMPARING sigmanstpgrm sigmaplant sigmamaterial.
*    DELETE  sigma_unreststock WHERE sigmadeliverydate NOT BETWEEN sigma_unreststock AND valdto.

    DATA(sigmanest_avablestka)  = sigmanestreqqty[].
    SORT sigmanest_avablestka BY mchbmatnra mchbplanta mchbstorageloca mchbcharga.
    DELETE ADJACENT DUPLICATES FROM sigmanest_avablestka COMPARING mchbmatnra mchbplanta mchbstorageloca mchbcharga.


    DATA(sigmanest_avablestkb)  = sigmanestreqqty[].
    SORT sigmanest_avablestkb BY  mardmatnrb plantb storagelocb.
    DELETE ADJACENT DUPLICATES FROM sigmanest_avablestkb COMPARING mardmatnrb plantb storagelocb.


    DATA(sigmanest_unique)  =  sigmanestreqqty[].
    SORT sigmanest_unique BY uuid  reqid sigmanstpgrm sigmaplant sigmamainmatnr.
    DELETE ADJACENT DUPLICATES FROM sigmanest_unique COMPARING uuid  reqid sigmanstpgrm sigmaplant sigmamainmatnr.


    SELECT FROM mara
      FIELDS
      matnr
      INTO TABLE @DATA(mara).
    IF sy-subrc  = 0.
    ELSE.
    ENDIF.

    LOOP AT sigmanest_temp ASSIGNING FIELD-SYMBOL(<fs_sigma>).

      READ TABLE mara INTO DATA(ls_mara) WITH KEY matnr    =  <fs_sigma>-materialb.
      IF sy-subrc  = 0.

        ls_stockdata-material             = <fs_sigma>-materiala.
        ls_stockdata-plant                = <fs_sigma>-plant.

**        ls_stockdata-unrestricmatnra      = ( REDUCE labst( INIT lv_unresstcka TYPE labst
**                                                        FOR ls_stck IN sigmanest_avablestka "stock_temp
**                                                        WHERE ( mardmatnra = <fs_sigma>-materiala "material "#EC CI_STDSEQ
**                                                                AND planta = <fs_sigma>-plant
**
**
**                                                               )
**                                                 NEXT lv_unresstcka = lv_unresstcka + ls_stck-unrestricteda ) ) .

        ls_stockdata-unrestricmatnra      =  REDUCE labst( INIT lv_unresstcka TYPE labst
                                                        FOR ls_stck IN sigmanest_avablestka "stock_temp
                                                        WHERE ( mchbmatnra = <fs_sigma>-materiala "material "#EC CI_STDSEQ
                                                                AND mchbplanta = <fs_sigma>-plant
                                                                AND  unrestricteda > 0


                                                               )
                                                 NEXT lv_unresstcka = lv_unresstcka + 1 ) .


**        ls_stockdata-qualityinspecmatnra   = ( REDUCE insme( INIT lv_qtyinspeca TYPE insme
**                                                               FOR ls_stck IN sigmanest_avablestka "stock_temp
**                                                               WHERE ( mardmatnra = <fs_sigma>-materiala "material "#EC CI_STDSEQ
**                                                                       AND planta = <fs_sigma>-plant
**
**
**                                                                      )
**                                                        NEXT lv_qtyinspeca = lv_qtyinspeca + ls_stck-qualityinspectiona ) ) .

        ls_stockdata-qualityinspecmatnra      =  REDUCE insme( INIT lv_qtyinspeca TYPE insme
                                                        FOR ls_stck IN sigmanest_avablestka "stock_temp
                                                        WHERE ( mchbmatnra = <fs_sigma>-materiala "material "#EC CI_STDSEQ
                                                                AND mchbplanta = <fs_sigma>-plant
                                                                AND  qualityinspectiona > 0


                                                               )
                                                 NEXT lv_qtyinspeca = lv_qtyinspeca + 1 ) .



        ls_stockdata-unrestricmatnrb            = ( REDUCE labst( INIT lv_unresstckb TYPE labst
                                                        FOR ls_stck IN sigmanest_avablestkb "stock_temp
                                                        WHERE ( mardmatnrb = <fs_sigma>-materialb "material "#EC CI_STDSEQ
                                                                AND plantb = <fs_sigma>-plant

                                                               )
                                                 NEXT lv_unresstckb = lv_unresstckb + ls_stck-unrestrictedb ) ) .

        ls_stockdata-qualityinspecmatnrb         = ( REDUCE insme( INIT lv_qtyinspecb TYPE insme
                                                               FOR ls_stck IN sigmanest_avablestkb "stock_temp
                                                               WHERE ( mardmatnrb = <fs_sigma>-materialb "material "#EC CI_STDSEQ
                                                                       AND plantb = <fs_sigma>-plant

                                                                      )
                                                        NEXT lv_qtyinspecb = lv_qtyinspecb + ls_stck-qualityinspectionb ) ) .

        READ TABLE sigmanestreqqty INTO DATA(ls_sigma) WITH KEY marcmatnr   =  <fs_sigma>-materialb
                                                                marcplant   = <fs_sigma>-plant.
        IF sy-subrc   = 0.
          ls_stockdata-safetystock    =  ls_sigma-safetystockmaterialb.
        ENDIF.

        ls_stockdata-totalavailablestock      = ls_stockdata-unrestricmatnra    "ls_stockdata-totalavailablestock =
                                              + ls_stockdata-qualityinspecmatnra
                                              + ls_stockdata-unrestricmatnrb
                                              + ls_stockdata-qualityinspecmatnrb .

        ls_stockdata-unrestricted                 = ( REDUCE insme( INIT lv_reqqty TYPE insme
                                                               FOR ls_stck IN sigma_unreststock "stock_temp
                                                               WHERE ( mardmatnrb = <fs_sigma>-materialb "#EC CI_STDSEQ
                                                                       AND plantb = <fs_sigma>-plant
                                                                       AND sigmadeliverydate BETWEEN <fs_sigma>-validfrm AND <fs_sigma>-valdto
                                                                      )
                                                        NEXT lv_reqqty = lv_reqqty + ls_stck-sigmarequiredqty ) ) .

        ls_stockdata-requiredquantity  =  ( ls_stockdata-unrestricted + ls_stockdata-safetystock ) -  ls_stockdata-totalavailablestock.

        APPEND ls_stockdata TO lt_stockdata.

        CLEAR ls_stockdata.
      ENDIF.

    ENDLOOP.


    " Getting unique Materials

**    DATA(grn_unique_matnr)  = sigmanestreqqty[].
**    SORT grn_unique_matnr BY  mchbmatnra mchbplanta .
**    DELETE ADJACENT DUPLICATES FROM grn_unique_matnr   COMPARING mchbmatnra mchbplanta .

    BREAK ntt_abap6.
    DATA(grn_unique_matnr)  = sigmanestreqqty[].
    SORT grn_unique_matnr BY  sigmanstpgrm sigmaplant materiala .
    DELETE ADJACENT DUPLICATES FROM grn_unique_matnr   COMPARING sigmanstpgrm sigmaplant materiala.



    DATA(sigma_unquemat)  = sigmanestreqqty[].

    SORT sigma_unquemat  BY sigmanstpgrm sigmaplant sigmamaterial.
    DELETE ADJACENT DUPLICATES FROM sigma_unquemat COMPARING sigmanstpgrm sigmaplant sigmamaterial.


*    SELECT FROM @grn_unique_matnr   AS sigmanestmatnr
    SELECT FROM @grn_unique_matnr   AS sigmanestmatnr
      INNER JOIN eord        AS sourcelist
      ON sourcelist~matnr   =  sigmanestmatnr~materiala        "mchbmatnra             "materiala
      AND sourcelist~werks   = sigmanestmatnr~plant            "mchbplanta             "planta
      LEFT OUTER JOIN equk    AS equk
      ON equk~matnr      = sourcelist~matnr
      AND equk~werks    = sourcelist~werks
      LEFT OUTER JOIN equp   AS equp
      ON equp~qunum   = equk~qunum
      AND equp~lifnr   = sourcelist~lifnr

      LEFT OUTER JOIN i_purchasingdocumentitem  AS ekpo
      ON ekpo~purchasingdocument   =  sourcelist~ebeln
      AND ekpo~purchasingdocumentitem   = sourcelist~ebelp
      LEFT  OUTER JOIN eket AS eket
      ON eket~ebeln   = ekpo~purchasingdocument
      AND eket~ebelp   = ekpo~purchasingdocumentitem

      FIELDS
          sigmanestmatnr~materiala   AS grn_mata,
          sigmanestmatnr~materialb   AS grn_matb,
          sigmanestmatnr~sigmanstpgrm  AS sigmanestprogram,
          sigmanestmatnr~plant       AS plant,
          sigmanestmatnr~sigmadeliverydate  AS sigmadeliverydate,
          sourcelist~matnr    AS sourcematnr,
          sourcelist~werks    AS sourceplant,
          sourcelist~zeord    AS sourceord,
          sourcelist~lifnr    AS sourcesupplier,
          sourcelist~ebeln    AS sourcepono,
          sourcelist~ebelp    AS sourcepoitem,
          sourcelist~vdatu    AS validfrom,
          sourcelist~bdatu    AS validto,
          equp~quote          AS quotapercentage,
          equp~qupos          AS quotaarragementitem,
          equp~qunum          AS quotaarragementnumber,
          equp~lifnr          AS quotasupplier,
         (  ekpo~targetquantity - ekpo~orderquantity  ) AS openquantity,
          eket~ebeln          AS schedulepo,
          eket~ebelp          AS schedulepoitem,
          eket~etenr          AS schedulelines,
          eket~menge           AS scheduledqty,
          ekpo~targetquantity  AS targetquantity

      INTO TABLE @DATA(scheduledata).


    DATA(schedule_temp)  = scheduledata[].
    SORT schedule_temp BY schedulepo schedulepoitem schedulelines.
    DELETE ADJACENT DUPLICATES FROM schedule_temp COMPARING schedulepo schedulepoitem schedulelines.


    DATA(schedule_agreemnts)  = scheduledata[].
    SORT schedule_agreemnts BY  grn_mata plant sigmanestprogram sourcematnr sourceplant sourceord. "sigmanestprogram.
    DELETE ADJACENT DUPLICATES FROM schedule_agreemnts  COMPARING grn_mata plant sigmanestprogram sourcematnr sourceplant sourceord. "sigmanestprogram.


    DATA: lv_zprodaet_minus1 TYPE datum.

    DATA: lv_total_req         TYPE insme,
          lv_remaining_req     TYPE insme,
          lv_quota_qty         TYPE insme,
          lv_already_scheduled TYPE insme,
          lv_po_balance        TYPE insme,
          lv_allocate_qty      TYPE insme,
          lv_rem               TYPE insme,
          lv_qtyinkgs          TYPE insme,
          lv_qtyinkgspr        TYPE insme.

    SELECT FROM marm AS uom_material
      FIELDS uom_material~matnr,
             uom_material~meinh,
             uom_material~umrez
      WHERE meinh   =  'ST'
      INTO TABLE @DATA(uom_values).


    BREAK ntt_abap6.

    DATA: lv_prev_matnr TYPE matnr,
          lv_prev_plant TYPE werks_d.


    LOOP AT schedule_agreemnts ASSIGNING FIELD-SYMBOL(<fs_schedule>).

      lv_zprodaet_minus1 = <fs_schedule>-sigmadeliverydate - 1.
      IF lv_zprodaet_minus1 NOT BETWEEN <fs_schedule>-validfrom AND <fs_schedule>-validto.
        CONTINUE.
      ENDIF.
      APPEND VALUE #(
        grn_mata               = <fs_schedule>-grn_mata
        grn_matb               = <fs_schedule>-grn_matb
        sigmanestprogram       = <fs_schedule>-sigmanestprogram
        plant                  = <fs_schedule>-plant
        sigmadeliverydate      = <fs_schedule>-sigmadeliverydate

        sourcematnr            = <fs_schedule>-sourcematnr
        sourceplant            = <fs_schedule>-sourceplant
        sourceord              = <fs_schedule>-sourceord
        sourcesupplier         = <fs_schedule>-sourcesupplier
        sourcepono             = <fs_schedule>-sourcepono
        sourcepoitem           = <fs_schedule>-sourcepoitem
        validfrom              = <fs_schedule>-validfrom
        validto                = <fs_schedule>-validto

        quotapercentage        = <fs_schedule>-quotapercentage
        quotaarragementitem    = <fs_schedule>-quotaarragementitem
        quotaarragementnumber  = <fs_schedule>-quotaarragementnumber
        quotasupplier          = <fs_schedule>-quotasupplier

        openquantity           = <fs_schedule>-openquantity
        schedulepo             = <fs_schedule>-schedulepo
        schedulepoitem         = <fs_schedule>-schedulepoitem
        schedulelines          = <fs_schedule>-schedulelines
        scheduledqty           = <fs_schedule>-scheduledqty
        targetquantity         = <fs_schedule>-targetquantity
      ) TO final_records.



    ENDLOOP.

    DATA(final_records_temp)  = final_records[].
    SORT final_records_temp BY  sourcematnr sourceplant sourceord .
    DELETE ADJACENT DUPLICATES FROM final_records_temp  COMPARING  sourcematnr sourceplant sourceord .


    " Loop through vendor quota agreements
    LOOP AT final_records_temp ASSIGNING FIELD-SYMBOL(<fs_records>).

      " Detect material/plant change
      IF lv_prev_matnr IS INITIAL OR
         <fs_schedule>-grn_mata <> lv_prev_matnr OR
         <fs_schedule>-plant    <> lv_prev_plant.

        " Reset lv_rem when combination changes
        lv_rem = 0.

        " Update current combination trackers
        lv_prev_matnr = <fs_records>-grn_mata.
        lv_prev_plant = <fs_records>-plant.

      ENDIF.

      " --- Get requirement qty for this material/plant
      READ TABLE lt_stockdata INTO DATA(ls_reqty)
           WITH KEY material = <fs_records>-grn_mata
                    plant    = <fs_records>-plant.
      IF sy-subrc <> 0.
        CONTINUE. " no stock requirement for this combination
      ENDIF.

      DATA(total_sched_agr)    =       REDUCE insme(
                                          INIT lv_total TYPE insme
                                           FOR ls_schedul IN schedule_temp
                                           WHERE ( grn_mata  = <fs_records>-grn_mata
                                              AND plant      = <fs_records>-plant
                                                       )
                                        NEXT lv_total = lv_total + ls_schedul-scheduledqty ).

      " requirement left for this material
      lv_total_req     = ls_reqty-requiredquantity - total_sched_agr.
      lv_remaining_req =   lv_rem  . "lv_total_req.

      " validity check
*      lv_zprodaet_minus1 = <fs_schedule>-sigmadeliverydate - 1.
*      IF lv_zprodaet_minus1 NOT BETWEEN <fs_schedule>-validfrom AND <fs_schedule>-validto.
*        CONTINUE.
*      ENDIF.

      " calculate vendor’s quota share
      lv_quota_qty = ( ( ( lv_total_req * <fs_schedule>-quotapercentage ) / 100 ) + lv_rem ).

      " already scheduled for this PO item
      lv_already_scheduled = REDUCE insme(
                               INIT lv TYPE insme
                               FOR ls_schedul IN schedule_temp
                               WHERE ( schedulepo     = <fs_records>-sourcepono
                                       AND schedulepoitem = <fs_records>-sourcepoitem )
                               NEXT lv = lv + ls_schedul-scheduledqty ).

      " balance left in vendor’s schedule agreement
      lv_po_balance = <fs_records>-targetquantity - lv_already_scheduled.

      " allocatable qty
      lv_allocate_qty = lv_quota_qty.
      IF lv_po_balance < lv_allocate_qty.
        lv_allocate_qty = lv_po_balance.
      ENDIF.

      " create schedule line if > 0
      IF lv_allocate_qty > 0.
        APPEND VALUE #( purchaseorder      = <fs_records>-sourcepono
                        po_item            = <fs_records>-sourcepoitem
                        sched_line         = ''
                        delivery_date      = <fs_records>-sigmadeliverydate
                        quantity           =  lv_allocate_qty "lv_qtyinkgs
                        vendor             = <fs_records>-quotasupplier
                        quota_arrangement  = <fs_records>-quotaarragementnumber
                        quota_arr_item     = <fs_records>-quotaarragementitem
                        materiala           = <fs_records>-grn_mata
                        materialb          =  <fs_records>-grn_matb
                        plant              = <fs_records>-plant )
               TO lt_final_schedule.

      ENDIF.


      lv_remaining_req = lv_quota_qty - lv_allocate_qty. "lv_remaining_req


      " Track remaining balances
      APPEND VALUE #( material      =  <fs_records>-grn_mata
                      materialb     =  <fs_records>-grn_matb
                      plant         = <fs_records>-plant
                      remaing_qty   =   lv_remaining_req
                      quota_qty      = lv_quota_qty
                      allocate_qty   = lv_allocate_qty
                      quota_percent   = <fs_records>-quotapercentage
                      vendor     = <fs_records>-quotasupplier
                      po_no      = <fs_records>-sourcepono
                      po_item    = <fs_records>-sourcepoitem
                      po_balance = lv_po_balance - lv_allocate_qty
                      delivery_date =  <fs_records>-sigmadeliverydate
                      )
             TO lt_vendor_balance.


      lv_rem   = lv_remaining_req.


    ENDLOOP.

    BREAK ntt_abap6.


    DATA(lt_vendor_bal_temp) = lt_vendor_balance[].


    DATA(lv_vendorindex)  = 0.

    LOOP AT lt_vendor_bal_temp INTO DATA(ls_vendor_bal).
      lv_vendorindex += 1.

      APPEND VALUE #(

      index           =  lv_vendorindex
      material        =  ls_vendor_bal-material
      materialb       =  ls_vendor_bal-materialb
      plant           =  ls_vendor_bal-plant
      remaing_qty     =  ls_vendor_bal-remaing_qty
      quota_qty       =  ls_vendor_bal-quota_qty
      allocate_qty    =  ls_vendor_bal-allocate_qty
      quota_percent   =  ls_vendor_bal-quota_percent
      vendor          =  ls_vendor_bal-vendor
      po_no           =  ls_vendor_bal-po_no
      po_item         =  ls_vendor_bal-po_item
      po_balance      =  ls_vendor_bal-po_balance

          )

        TO lt_vendor_index .
    ENDLOOP.


    SORT lt_vendor_index DESCENDING BY index material plant.
    DELETE ADJACENT DUPLICATES FROM lt_vendor_index  COMPARING  material plant.


    LOOP AT lt_vendor_index ASSIGNING FIELD-SYMBOL(<fs_redistribution>).

      ls_vendor_redistribution-material   =  <fs_redistribution>-material.

      DATA(lv_remaining_to_allocate) = <fs_redistribution>-remaing_qty.

      LOOP AT lt_vendor_balance INTO DATA(ls_ven)
        WHERE material = <fs_redistribution>-material AND plant  = <fs_redistribution>-plant.

        IF lv_remaining_to_allocate <= 0.
          CONTINUE.
        ENDIF.


        " Determine allocatable quantity for this vendor
        DATA(lv_re_allocate) = ls_ven-po_balance.

        IF lv_re_allocate > lv_remaining_to_allocate.
          lv_re_allocate = lv_remaining_to_allocate.
        ENDIF.

*        IF ls_ven-po_balance  >=   <fs_redistribution>-remaing_qty.
        IF lv_re_allocate > 0.
          DATA : remaing_po_balance TYPE insme.
          remaing_po_balance  =  ls_ven-po_balance   -  <fs_redistribution>-remaing_qty.
          DATA(lv_reallocateqty)   =  <fs_redistribution>-remaing_qty.

          " Now update lt_final_schedule quantity for same PO + Item
          READ TABLE lt_final_schedule ASSIGNING FIELD-SYMBOL(<fs_qtyupd>)
            WITH KEY purchaseorder = ls_ven-po_no
                     po_item       = ls_ven-po_item.

          IF sy-subrc = 0.
            "Found existing line to update qty
            <fs_qtyupd>-quantity = <fs_qtyupd>-quantity + lv_reallocateqty.
          ENDIF.

          "Decrease both balances
          lv_remaining_to_allocate -= lv_re_allocate.
          ls_ven-po_balance        -= lv_re_allocate.

        ENDIF.



      ENDLOOP.


      IF lv_remaining_to_allocate > 0.
        CLEAR ls_pr_creation.
        ls_pr_creation-materiala   = <fs_redistribution>-material.
        ls_pr_creation-plant       = <fs_redistribution>-plant.
        ls_pr_creation-materialb   =  <fs_redistribution>-materialb.
*        ls_pr_creation-quotano     =  <fs_redistribution>-quotaarragementnumber.
        ls_pr_creation-quantity    = lv_remaining_to_allocate.
        ls_pr_creation-deliv_date  = <fs_redistribution>-delivery_date.
        ls_pr_creation-sigmanestprogram  =  <fs_schedule>-sigmanestprogram.


        APPEND ls_pr_creation TO lt_pr_creation.
      ENDIF.




    ENDLOOP.


    DATA: lt_schedule      TYPE TABLE OF bapimeoutschedule,
          lt_schedulex     TYPE TABLE OF bapimeoutschedulex,
          lt_return        TYPE TABLE OF bapiret2,
          ls_schedule      TYPE bapimeoutschedule,
          ls_schedulex     TYPE bapimeoutschedulex,
          ls_sc_component  TYPE bapimeoutcomponent,
          lt_sc_component  TYPE TABLE OF bapimeoutcomponent,
          lt_sc_componentx TYPE TABLE OF bapimeoutcomponentx,
          ls_sc_componentx TYPE bapimeoutcomponentx.


    LOOP AT lt_final_schedule ASSIGNING FIELD-SYMBOL(<fs_final>).

      CLEAR: ls_schedule, ls_schedulex.

      " --- Important: leave sched_line empty for new line ---
      ls_schedule-item_no          = <fs_final>-po_item.
      ls_schedule-sched_line       = ''.   " Blank = insert new line
      ls_schedule-del_datcat_ext   = 'D'.
      ls_schedule-delivery_date    =  |{ <fs_final>-delivery_date DATE = USER }|.  "<fs_final>-delivery_date.
      ls_schedule-quantity         = <fs_final>-quantity.

      " Now the flags
      ls_schedulex-item_no         = <fs_final>-po_item.
      ls_schedulex-item_nox        = abap_true.
      ls_schedulex-sched_linex     = abap_true.
      ls_schedulex-del_datcat_ext  = abap_true.
      ls_schedulex-delivery_date   = abap_true.
      ls_schedulex-sched_line      = ''.
      ls_schedulex-delivery_date   = abap_true.
      ls_schedulex-quantity        = abap_true.



      ls_sc_component-item_no      = <fs_final>-po_item.
      ls_sc_component-material     = <fs_final>-materiala.
      ls_sc_component-plant        = <fs_final>-plant.

      ls_sc_componentx-item_no     = <fs_final>-po_item.
      ls_sc_componentx-item_nox    = abap_true.
      ls_sc_componentx-sched_line  = abap_true.
      ls_sc_componentx-material    = abap_true.
      ls_sc_componentx-plant       = abap_true.

      APPEND ls_schedule  TO lt_schedule.
      APPEND ls_schedulex TO lt_schedulex.
      APPEND ls_sc_component TO lt_sc_component.
      APPEND ls_sc_componentx TO lt_sc_componentx.


      CALL FUNCTION 'BAPI_SCHEDULE_MAINTAIN'
        EXPORTING
          purchasingdocument = <fs_final>-purchaseorder " SA number
        TABLES
          schedule           = lt_schedule
          schedulex          = lt_schedulex
          return             = lt_return.

**
**      TRY.
**          ls_return_data-uuid    =   cl_system_uuid=>create_uuid_x16_static( ).
**        CATCH cx_uuid_error.
**      ENDTRY.

      DELETE lt_return WHERE type  =  'I' OR type   =  'W'.

      TRY.
**get TIME STAMP FIELD data(createdat).
          DATA(msg_logs) = VALUE zpp_autocr_schdl(
          uuid           = cl_system_uuid=>create_uuid_x16_static( )
          ud_by          =  sy-uname
          materiala      =  <fs_final>-materiala
          materialb      = <fs_final>-materialb
          plant          = <fs_final>-plant
          type           = VALUE #( lt_return[ message_v2  = <fs_final>-purchaseorder ]-type OPTIONAL )
          message        =  VALUE #( lt_return[ message_v2  = <fs_final>-purchaseorder ]-message OPTIONAL )
          poschedleno    = <fs_final>-purchaseorder
          salineitemno   = <fs_final>-po_item
          deliverydate   = <fs_final>-delivery_date
          createdby      = sy-uname
          createat       = sy-uzeit
          createddate    = sy-datum
*      lastchangedat


           ).


          MODIFY  zpp_autocr_schdl FROM msg_logs.
          CLEAR msg_logs.
        CATCH cx_uuid_error.
      ENDTRY.


      CALL FUNCTION 'BAPI_TRANSACTION_COMMIT'
        EXPORTING
          wait = 'X'.


      CLEAR     lt_schedule.
      REFRESH   lt_schedule.
      CLEAR     lt_schedulex.
      REFRESH   lt_schedulex.
      CLEAR lt_return.

    ENDLOOP.

    WAIT UP TO 2 SECONDS.



**===>DATA DECLARATIONS FOR PURCHASE REQUISTION.
    DATA : lv_pr_number     TYPE bapimereqheader-preq_no,
           ls_pr_header     TYPE bapimereqheader,           "STRUCTURE FOR HEADER DATA FIELDS
           ls_pr_headerx    TYPE bapimereqheaderx,          "STRUCTURE FOR HEADER FLAG DATA FIELDS
           lt_returnpr      TYPE TABLE OF bapiret2,
           lv_item          TYPE i,
           ls_pr_exp_header TYPE bapimereqheader,
           ls_pritem        TYPE bapimereqitemimp,
           ls_pritemx       TYPE bapimereqitemx,
           lt_pritem        TYPE TABLE OF bapimereqitemimp,
           lt_pritemx       TYPE TABLE OF bapimereqitemx.

    ls_pr_header-pr_type = 'ZAPR'.
    ls_pr_headerx-pr_type   = 'X'.


*    LOOP AT lt_pr_cr ASSIGNING FIELD-SYMBOL(<fs_pr>).
    LOOP AT lt_pr_creation ASSIGNING FIELD-SYMBOL(<fs_pr>).

      READ TABLE uom_values INTO DATA(ls_uomvaluespr)
           WITH KEY matnr = <fs_pr>-materiala.
      IF sy-subrc   = 0.
        <fs_pr>-quantity   =   ( <fs_pr>-quantity * ls_uomvaluespr-umrez ).
      ENDIF.


      ls_pritem-preq_item    =  '00999'.
      ls_pritem-material     =   <fs_pr>-materiala.
      ls_pritem-plant        =    <fs_pr>-plant.
      ls_pritem-trackingno   = 'SIGNEST-PR'.
*      ls_pritem-quantity     = <fs_pr>-pr_qty.
      ls_pritem-quantity     = <fs_pr>-quantity.
      ls_pritem-unit         = 'PC'.
      ls_pritem-deliv_date   =  <fs_pr>-deliv_date. "deliverydate.  "|{ <fs_pr>-deliv_date DATE = USER }|.
      ls_pritem-period_ind_expiration_date   = 'D'.

      APPEND ls_pritem    TO  lt_pritem.

      ls_pritemx-preq_item    =  '00999'.
      ls_pritemx-material     =   'X'.
      ls_pritemx-plant        =   'X'.
      ls_pritemx-trackingno   =   'X'.
      ls_pritemx-quantity     =   'X'.
      ls_pritemx-unit         =   'X'.
      ls_pritemx-deliv_date   =   'X'.
      ls_pritemx-period_ind_expiration_date   = 'D'.

      APPEND ls_pritemx    TO  lt_pritemx.

      CALL FUNCTION 'BAPI_PR_CREATE'
        EXPORTING
          prheader  = ls_pr_header
          prheaderx = ls_pr_headerx
        TABLES
          return    = lt_return                   "lt_returnpr
          pritem    = lt_pritem
          pritemx   = lt_pritemx.


      DELETE lt_return WHERE type  =  'I' OR type   =  'W'.
      TRY.
          msg_logs = VALUE zpp_autocr_schdl(
          uuid         = cl_system_uuid=>create_uuid_x16_static( )
          ud_by        = sy-uname
          materiala    = <fs_pr>-materiala
          materialb    = <fs_pr>-materialb
          plant        = <fs_pr>-plant
          type         = VALUE #( lt_return[ 1 ]-type OPTIONAL )
          message      =  VALUE #( lt_return[ 1 ]-message OPTIONAL )
          prnumber     = VALUE #( lt_return[ 1 ]-message_v1 OPTIONAL )
          deliverydate = <fs_pr>-deliv_date "deliverydate
          createdby      = sy-uname
          createat       = sy-uzeit
          createddate    = sy-datum

           ).


          MODIFY  zpp_autocr_schdl FROM msg_logs.
          CLEAR msg_logs.
        CATCH cx_uuid_error.
      ENDTRY.
      READ TABLE lt_return INTO DATA(ls_type) WITH KEY type = 'S'.
      IF sy-subrc  =  0.
        LOOP AT sigmanest_unique INTO DATA(ls_sigmanest) WHERE ( sigmamaterial = <fs_pr>-materialb
                                                           AND plant  =  <fs_pr>-plant
                                                           AND sigmanstpgrm = <fs_pr>-sigmanestprogram ).  "sigmanestprog ).

          UPDATE zsigmanest_head
             SET z_pr = 'X'
             WHERE zmatnr  = <fs_pr>-materialb
               AND zwerks  = <fs_pr>-plant
               AND zsigmanest_prgm = <fs_pr>-sigmanestprogram.  "sigmanestprog.


*          MODIFY zsigmanest_head FROM pr_indicate.
*          CLEAR pr_indicate.
*          CLEAR ls_type.
        ENDLOOP.

      ENDIF.


      CALL FUNCTION 'BAPI_TRANSACTION_COMMIT'
        EXPORTING
          wait = 'X'.



      CLEAR lt_return.
      CLEAR lt_pritem.
      CLEAR lt_pritemx.

    ENDLOOP.

    WAIT UP TO 2 SECONDS.



  ENDMETHOD.
ENDCLASS.

********************************************************************************

Report 

*&---------------------------------------------------------------------*
*& Report ZPP_AUTOCREATION_SCHEDLE
*&---------------------------------------------------------------------*
*&
*&---------------------------------------------------------------------*
REPORT ZPP_AUTOCREATION_SCHEDLE.

*zautocreationschedulelines=>autocreate_schedulelines( ).

SELECTION-SCREEN PUSHBUTTON /1(25) btn_exec USER-COMMAND run.

INITIALIZATION.
  btn_exec = 'MRP RUN'.

AT SELECTION-SCREEN.
  CASE sy-ucomm.
    WHEN 'RUN'.
      zautocreationschedulelines=>autocreate_schedulelines( ).
  ENDCASE.
  ************************************************************************************
