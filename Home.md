# SIAL Grammar

Sial is not case sensitive, except for string literals.  EOLs are significant white space.

***

Sial ::= EOLsopt ImportProgList  Program
	
Program ::= sial Ident  EOLs  DecList StatementList  endsial  Ident EOLsopt

EOLsopt ::=  %empty | EOLs 

EOLs ::=  SINGLE_LINE_COMMENT  |  EOL | EOLs EOL 
	
ImportProgList ::= %empty | ImportProgList ImportProg 

ImportProg ::= import STRINGLIT EOLs --use STRINGLIT for case sensitive file name, should have .sialx suffix 


### Declarations	 
Modifiersopt$$Modifier ::= %Empty | Modifiers
						 
Modifiers ::= Modifier   | Modifiers Modifier

Modifier ::=  'predefined' |  'contiguous' |  'sparse'

DecList ::= %empty | DecList Dec EOLs

Dec ::= ScalarDec  | ArrayDec  |  IndexDec | SubIndexDec | IntDec  | ProcDec | SpecialDec
	 
ScalarDec ::= Modifiersopt scalar Ident ScalarInitializationOpt

ScalarInitializationOpt ::= %empty | '=' DOUBLELIT
	  
IntDec ::= Modifiersopt   int  Ident  IntInitializationOpt

IntInitializationOpt$IntInitialValue ::= %empty | '=' INTLIT
	   
ArrayDec ::= Modifiersopt  ArrayKind Ident '[' DimensionList ']'

ArrayKind$ArrayKind ::= static | temp  | local | distributed | served
		
DimensionList ::= Dimension | DimensionList ',' Dimensio

Dimension ::= Ident

IndexDec ::= Modifiersopt IndexKind Ident = Range

IndexKind ::= aoindex | moindex | moaindex | mobindex | index | laindex
		 
SubIndexDec ::= subindex Ident of Ident 			  

Range ::= RangeVal ':' RangeVal

RangeVal ::= INTLIT  | '-'$ INTLIT  |  Ident



ProcDec ::= proc Ident EOLs StatementList endproc Ident  

SpecialDec ::= special  Ident  IdentOpt   
   --the Signature isn't really an ident, but is a list made up of r (read) w(write) u(update) indicating the intent of each argument.  There must be exactly one intent for each argument
	
IdentOpt ::= Ident | %empty
	

### Statements 
StatementList ::= %empty | StatementList Statement EOLs 
	 
WhereClause ::= where RelationalExpression

WhereClauseList ::= %empty | WhereClauseList WhereClause EOLs
	 
Statement ::= call  Ident
	 
Statement ::= return
	  
Statement ::= stop
	 
Statement ::= server_barrier 
	  
Statement ::= sip_barrier
	  
Statement ::= do Ident  EOLs WhereClauseList StatementList enddo Ident
	 
Statement ::= do Ident in Ident EOLs  WhereClauseList StatementList enddo Ident in Ident
	 
Statement ::= pardo Indices EOLs WhereClauseList StatementList endpardo Indices
	 
Statement ::= section EOLs  StatementList  endsection 
 
Statement ::= exit
	 
Statement ::=  cycle Ident
	 
Statement ::=  if RelationalExpression EOLs StatementList endif
	 
Statement ::= if RelationalExpression EOLs StatementList  else EOLs StatementList endif 
	 	 
Statement ::= allocate Ident AllocIndexListopt
	
Statement ::= deallocate Ident AllocIndexListopt
	
AllocIndex ::= Ident | '*'
	
AllocIndexList ::= AllocIndex | AllocIndexList ',' $ AllocIndex

AllocIndexListopt ::= %empty | '[' AllocIndexList ']'
	
Statement ::= allocate contiguous Ident '[' ContiguousIndexRangeExprList ']'

Statement ::= deallocate contiguous Ident '[' ContiguousIndexRangeExprList ']'
	
ContiguousIndexRangeExpr ::=  Expression ':' Expression

ContiguousIndexRangeExprList ::= ContiguousIndexRangeExpr | ContiguousIndexRangeExprList ',' ContiguousIndexRangeExpr

Statement ::= create Ident 
	 
Statement ::=  delete Ident 
	
Statement ::= put DataBlock AssignOp DataBlock
	
Statement ::=  get  DataBlock
	
Statement ::= prepare DataBlock  AssignOp DataBlock
	
Statement ::= request DataBlock 
	
Statement ::= collective Ident AssignOp Expression
	
Statement::= destroy Ident

Statement ::= print$ Expression

Statement ::= println Expression

Arg ::= ContiguousDataBlock | DataBlock | IDENTIFIER | DOUBLELIT | INTLIT

ArgList ::=  %empty | ArgList Arg

Statement ::= execute Ident ArgList

Statement ::=  Ident AssignOp Expression
	 
Statement  ::= DataBlock AssignOp Expression

Statement ::= ContiguousDataBlock AssignOp Expression

Statement ::= gpu_on EOLs StatementList gpu_off
	 
Statement ::= gpu_allocate Arg

Statement ::= gpu_free Arg

Statement ::= gpu_put Arg

Statement ::= gpu_get Arg
	
Statement ::= set_persistent Ident StringLiteral

Statement ::= restore_persistent Ident StringLiteral
	 
Statement ::= assert_same  Ident

Statement ::= broadcast_from Primary Ident

AssignOp ::= '=' | '+=' | '-=' | '*='

DataBlock ::= Ident '[' Indices ']'

Indices ::= Ident | Indices ',' Ident
	
ContiguousDataBlock ::= Ident '[' ContiguousIndexRangeExprList ']'

### Expressions
	
RelOp  ::= '<'$op | '>'$op | '<='$op | '>='$op  | '=='$op | '!='$op 
	
RelationalExpression ::= Expression RelOp Expression

Expression ::= Term  |  Expression '+' Term |  Expression '-' Term
	
Term ::= ExponentExpression |= Term '*' ExponentExpression  | Term '/' ExponentExpression  | Term '^' ExponentExpression

	
ExponentExpression ::= CastExpression | ExponentExpression  '**' CastExpression

CastExpression ::= UnaryExpression |  '('  int ')' CastExpression | '('  scalar ')' CastExpression

UnaryExpression ::= Primary

UnaryExpression ::= '-' Primary | 'sqrt'$ Primary

Primary ::= '(' Expression ')'

Primary ::= INTLIT | DOUBLELIT | Ident | DataBlock | ContiguousDataBlock | StringLiteral

StringLiteral ::= STRINGLIT

Ident ::= IDENTIFIER



-- LPG note:  
--   on the lhs  a @ following a symbol specifies the name of the AST node
--  on the rhs, a $ folllowing a symbol means that it is omitted from the AST node.  A $$ means that the AST node creates a list
%Globals
    /.import org.eclipse.imp.parser.IParser;
      import sial.parser.context.*;
	  import java.util.Date;
	  import java.util.ArrayList;
	  import java.util.List;
	  import sial.parser.context.ExpressionType.EType;
	  import java.util.EnumSet;
    ./
%End

%Define
    $ast_class /.Object./
    $additional_interfaces /., IParser./
%End

	%Terminals
	--terminals whose alias is not a valid Java identifier
	COMMA ::= ','
	PLUS ::= '+'
	MINUS ::= '-'
	STAR ::= '*'
	SLASH ::= '/'
	TENSOR ::= '^'
	GREATER ::= '>'
	GEQ ::= '>='
	LESS ::= '<'
	LEQ ::= '<='
	EQ ::= '=='
	NEQ ::= '!='
	-- AND ::= '&&'
	-- OR ::= '||'
	ASSIGN ::= '='
	PLUS_ASSIGN ::= '+='
	MINUS_ASSIGN ::= '-='
	STAR_ASSIGN ::= '*='
	LEFTPAREN ::= '('
	RIGHTPAREN ::= ')'
	LEFTSQUARE ::= '['
	RIGHTSQUARE ::= ']'
	COLON ::= ':'
	EXP ::= '**'
	
	%End

	%Start
		Sial
	%End
		
	
	
	%Rules		
	
	Sial ::= EOLsopt $  
	ImportProgList  
	Program
	
	/.
	  
	SymbolTable astSymbolTable;
	public SymbolTable getSymbolTable(){return astSymbolTable;}	
	public void setSymbolTable(SymbolTable sym){astSymbolTable = sym;}
	public boolean isSymbolTablePopulated(){return astSymbolTable.isSymbolTablePopulated();}
	
	String fileName;  //name of file containing source code, should be  canonical path
	public void setFileName(String fileName){this.fileName = fileName;}
	public String getFileName(){return fileName;}
	
	Date created;
	public boolean after(long modified){
	   return created.after(new Date(modified));
	}
	   
	public void  initialize(boolean isImported){
	astSymbolTable = new SymbolTable(this);
	created = new Date();
	this.isImported = isImported;
	}
	
	boolean isImported;  //indicates that this program is imported into another SIAL program
	public boolean isImported(){
	       return isImported;
    }
	

	
   ./
   
   Program ::= sial$ Ident$startName  EOLs$  
   DecList 
   StatementList  
   endsial$  Ident$endName EOLsopt$
   /.  
	 public String getStartName(){
	    return  getstartName().toString().toLowerCase();
	 }
	 
	 public String getEndName(){
	    return  getendName().toString().toLowerCase();
	 }
	 

	./
    EOLsopt$ ::=  %empty | EOLs$ 
	EOLs$ ::=  SINGLE_LINE_COMMENT$  |  EOL$ | EOLs$ EOL$ 
	
	ImportProgList$$ImportProg ::= %empty | ImportProgList ImportProg 

	ImportProg ::= import$ STRINGLIT EOLs$--use this to get case sensitive  file name which should have .sial or .sialx suffix 
	/. Sial importAst;
	  public void setAst(Sial ast){importAst = ast;}
	  public Sial getAst(){return importAst;}
	  public String getName(){
	       return ASTUtils.getStringVal(getSTRINGLIT().toString());
	  }
	 ./
	 
---declarations--------------------------	 
	 Modifiersopt$$Modifier ::= %Empty
                             | Modifiers
	 
							 
	Modifiers$$Modifier ::= Modifier
                          | Modifiers Modifier

    Modifier$Modifier ::=  'predefined'$modifier |  'contiguous'$modifier |  'sparse'$modifier


---	Modifier$Modifier ::= 'sip_consistent'$modifier | 'predefined'$modifier | 'scoped_extent'$modifier | 'contiguous'$modifier | 'auto_allocate'$modifier | 'sparse'
	 DecList$$Dec ::= %empty | DecList Dec EOLs$
	 Dec ::= ScalarDec  | ArrayDec  |  IndexDec | SubIndexDec | IntDec  | ProcDec | SpecialDec
	 
	 ScalarDec ::= Modifiersopt scalar$ Ident ScalarInitializationOpt
	 /.  public String getName(){
	   return getIdent().getName();
	   }
	  ./
	  
	  ScalarInitializationOpt$ScalarInitialValue ::= %empty | '=' DOUBLELIT
	  
	  IntDec ::= Modifiersopt   int$  Ident  IntInitializationOpt
	  /.  public String getName(){
		return getIdent().getName();
		}
	   ./
	   
	   IntInitializationOpt$IntInitialValue ::= %empty | '=' INTLIT
	   
	   
	   ArrayDec ::= Modifiersopt  ArrayKind Ident '['$ DimensionList ']'$
	   /.  public String getName(){
		 return getIdent().getName();
		 }
		 public String getTypeName(){
		 return getArrayKind().toString().toLowerCase();
		 }
		./
		
		ArrayKind$ArrayKind ::=
		static$akind 
		| temp$akind  
		| local$akind    
		| distributed$akind
		| served$akind
		
		
		DimensionList$$Dimension ::= Dimension | DimensionList ','$ Dimension
		Dimension ::= Ident
--		DimensionListopt ::= %empty |  '(' DimensionList ')' 
		
		IndexDec ::= Modifiersopt IndexKind Ident =$ Range
		/.  public String getName(){
		  return getIdent().getName();
		  }
		  public String getTypeName(){
		  return getIndexKind().getikind().toString().toLowerCase();
		  }   
		 ./
		 
		 IndexKind$IndexKind ::=
		 aoindex$ikind
		 | moindex$ikind
		 | moaindex$ikind
		 | mobindex$ikind
		 | index$ikind
		 | laindex$ikind
		 
		 SubIndexDec$SubIndexDec ::= subindex$ Ident of$ Ident$ParentIdent 			  
	/.  public String getName(){
	  return getIdent().getName();
	  }
	  public String getParentName(){
	  return getParentIdent().toString().toLowerCase();
	  }
	 ./
	 
	 Range ::= RangeVal$RangeValStart ':'$ RangeVal$RangeValEnd
	 RangeVal$IntLitRangeVal ::= INTLIT  
	 RangeVal$NegRangeVal ::= '-'$ INTLIT
	 RangeVal$IdentRangeVal ::=  Ident
	 /.
	   public String getName(){
	   return toString().toLowerCase();
	   }
	   IDec dec;
	   public void setDec(IDec dec) { this.dec = dec; }
	   public IDec getDec() { return dec; }
	  ./
	  

	  ProcDec ::= proc$ Ident EOLs$ StatementList endproc Ident$endIdent  
	  /.  public String getName(){
		return getIdent().getName();
		}
		private  int addr;  //index of start of proc in optable
		 public void setAddr(int addr){this.addr = addr;}
		 public int getAddr(){return addr;}
		 
		 private List<CallStatement> callSites = new ArrayList<CallStatement>();
		 public  List<CallStatement> getCallSites(){return callSites;}
	   ./

	SpecialDec ::= special$  Ident  IdentOpt$Signature   --the Signature isn't really an ident, but is a list made up of r (read) w(write) u(update) indicating the intent
	                                                                                                    -- of each argument.  There must be exactly one intent for each argument
	/.  public String getName(){
	  return getIdent().getName();
	  }
	  	 int addr;  //index of this function in function table
		 public void setAddr(int addr){this.addr = addr;}
		 public int getAddr(){return addr;}
		 
		 int numArgs; 
		 public void setNumArgs(int numArgs){this.numArgs = numArgs;}
		 public int  getNumArgs(){return numArgs;}
		 int[] intent;  //array holding intents for each argument.  
		 public void setIntent(int[] intent){this.intent = intent;}
		 public int[] getIntent(){return intent;}
	 ./
	 
--Sigopt ::= %empty | INTLIT

     IdentOpt ::= Ident | %empty
	 
	 
	 
	 StatementList$$Statement ::= %empty | StatementList Statement EOLs$ 
	 
	 WhereClause ::= where$ RelationalExpression
	 WhereClauseList ::= %empty | WhereClauseList WhereClause EOLs$
	 
	  Statement$CallStatement ::= call$  Ident
	 
	  Statement$ReturnStatement ::= return$
	  Statement$StopStatement ::= stop$
	 
	 --TODO check need for IdentOpt
	--TODO AcesHack decl is there to easily allow "binary compatibility" with existing sip
     --  and should be removed once the sip supports reading function names
     --this is treated as a call to execute _server_barrier
	 Statement$ServerBarrierStatement ::= server_barrier$ 
	  
	 --TODO  check need for IdentOpt
	--TODO AcesHack decl is there to easily allow "binary compatibility" with existing sip
     --  and should be removed once the sip supports reading function names
     --this is treated as a call to execute _sip_barrier, so the IDec is for the barrier superinstruction, not the IdentOpt
	 --Statement$SipBarrierStatement ::= sip_barrier$ IdentOpt
     Statement$SipBarrierStatement ::= sip_barrier$ 
	  
	 Statement$DoStatement ::= do$ Ident$StartIndex  EOLs$ 
	 WhereClauseList
	 StatementList 
	 enddo$ Ident$EndIndex
	 
	 Statement$DoStatementSubIndex ::= do$ Ident$StartIndex in$ Ident$StartParentIndex EOLs$		
	 WhereClauseList
	 StatementList
	 enddo$ Ident$EndIndex in$ Ident$EndParentIndex
	 
	 
	 
	 Statement$PardoStatement ::= pardo$ Indices$StartIndices EOLs$ 
	 WhereClauseList 
	 StatementList 
	 endpardo$ Indices$EndIndices
	 
	 Statement$Section ::= section$ EOLs$  --the endsection is treated like a server barrier
	 StatementList  -- all statements must be PardoStatements, but this will be verified during type checking
	 endsection$ 
	-- 	 /.
	--		//NOT CLEAR WHY THIS IS HERE!!!!
	 -- IDec dec;
	--  public void setDec(IDec dec) { this.dec = dec; }
	--  public IDec getDec() { return dec; }
	--  ./
	 
	 Statement$ExitStatement ::= exit$
	 
--	 Statement$CycleStatement ::=  cycle$ Ident
	 
	 Statement$IfStatement ::=  if$ RelationalExpression EOLs$ StatementList endif$
	 
	 Statement$IfElseStatement ::= if$ RelationalExpression EOLs$ StatementList$ifStatements  else$ EOLs$ StatementList$elseStatements endif$ 
	 	 
	Statement$AllocateStatement ::= allocate$ Ident AllocIndexListopt
	
	Statement$DeallocateStatement ::= deallocate$ Ident AllocIndexListopt
	
	AllocIndex$AllocIndexIdent ::= Ident
		/.
	  IDec dec;
	  public void setDec(IDec dec) { this.dec = dec; }
	  public IDec getDec() { return dec; }
      public boolean equals(Object obj){
       
       if (!(obj instanceof Ident)) return false;
       return  obj == null? false : (getIdent().toString().equalsIgnoreCase(((Ident)obj).getIDENTIFIER().toString()));
     }
	  public String getName(){
	       return toString().toLowerCase();
	  }
	 ./
	AllocIndex$AllocIndexWildCard ::= '*'$
	AllocIndexList$$AllocIndex ::= AllocIndex | AllocIndexList ',' $ AllocIndex
    AllocIndexListopt ::= %empty | '[' AllocIndexList ']'
	
	Statement$ContiguousAllocateStatement ::= allocate contiguous$ Ident '['$ ContiguousIndexRangeExprList ']'$

	Statement$ContiguousDeallocateStatement ::= deallocate contiguous$ Ident '['$ ContiguousIndexRangeExprList ']'$
	
--	ContiguousAllocIndexExpr$ContiguousAllocIndexSingleExpr ::= Expression
	ContiguousIndexRangeExpr$ContiguousIndexRangeExpr ::=  Expression$StartExpr ':' Expression$EndExpr
--	ContiguousAllocIndexExpr$ContiguousAllocIndexWildExpr ::= '*'$ 
	ContiguousIndexRangeExprList$$ContiguousIndexRangeExpr ::= ContiguousIndexRangeExpr | ContiguousIndexRangeExprList ',' $ ContiguousIndexRangeExpr

    Statement$CreateStatement ::= create$ Ident 
	 
	 Statement$DeleteStatement ::=  delete$ Ident 
	
	Statement$PutStatement ::= put$ DataBlock$LHSDataBlock AssignOp DataBlock$RHSDataBlock
	
	Statement$GetStatement ::=  get$  DataBlock
	
	Statement$PrepareStatement ::= prepare$ DataBlock$LHSDataBlock  AssignOp DataBlock$RHSDataBlock
	
	Statement$RequestStatement ::= request$ DataBlock 
	
--Statement$CollectiveStatement ::= collective$ Ident$LHSIdent AssignOp Ident$RHSIdent
Statement$CollectiveStatement ::= collective$ Ident AssignOp Expression
	
	
	Statement$DestroyStatement::= destroy$ Ident
	
--   Statement$PrintlnStatement ::= println$ StringLiteral
--	Statement$PrintStatement ::= print$ StringLiteral
--	Statement$PrintIndexStatement ::= print_index$ Ident
--    Statement$PrintScalarStatement::= print_scalar$ Ident --TODO rework this to take a unary expression
--	Statement$PrintIntStatement::= print_int$ Ident
    Statement$PrintStatement ::= print$ Expression
	Statement$PrintlnStatement ::= println$ Expression

Arg$ContiguousDataBlockArg ::= ContiguousDataBlock 
Arg$DataBlockArg ::= DataBlock
Arg$IdentArg ::= IDENTIFIER
	/.
	  IDec dec;
	  public void setDec(IDec dec) { this.dec = dec; }
	  public IDec getDec() { return dec; }
      public boolean equals(Object obj){
	       
	       if (!(obj instanceof Ident)) return false;
	       return  obj == null? false : (getIDENTIFIER().toString().equalsIgnoreCase(((Ident)obj).getIDENTIFIER().toString()));
	  }

	  public String getName(){
	       return toString().toLowerCase();
	  }
	 ./
Arg$DoubleLitArg ::= DOUBLELIT
Arg$IntLitArg ::= INTLIT
    ArgList$$Arg ::=  %empty | ArgList Arg
	Statement$ExecuteStatement ::= execute$ Ident ArgList
	--It would be better to have a comma separating the args
	

	--Statement$AssignStatement ::=  ScalarOrBlockVar AssignOp Expression
Statement$AssignToIdent ::=  Ident AssignOp Expression
	/. boolean slice;
	   boolean insert;
	   public boolean isSlice(){return slice;}
	   public void setSlice(boolean val){ slice = val; }
	   public boolean isInsert(){return insert;}
	   public void setInsert(boolean val){insert = val;}
	 ./ 
	 
Statement$AssignToBlock  ::= DataBlock AssignOp	 Expression
	/. boolean slice;
	   boolean insert;
	   public boolean isSlice(){return slice;}
	   public void setSlice(boolean val){ slice = val; }
	   public boolean isInsert(){return insert;}
	   public void setInsert(boolean val){insert = val;}
	 ./ 

Statement$AssignToContigousDataBlock ::= ContiguousDataBlock AssignOp Expression

Statement$GPUSection ::= gpu_on$ EOLs$
	 StatementList
	 gpu_off$
	 
Statement$GPUAllocate ::= gpu_allocate$ Arg
Statement$GPUFree ::= gpu_free$ Arg
Statement$GPUPut ::= gpu_put$ Arg
Statement$GPUGet ::= gpu_get$ Arg
	
	 Statement$SetPersistent ::= set_persistent$ Ident StringLiteral
	 --	/. 
	 -- String stringValue;
	 -- public void setStringValue(String stringValue){
	 --        this.stringValue = stringValue;
	 -- }
	 -- public String  getStringValue(){
	 --        return stringValue;
  --    }
	 -- 
	 --./
	 Statement$RestorePersistent ::= restore_persistent$ Ident StringLiteral
	 
	 Statement$AssertSame ::= assert_same$  Ident
	 Statement$BroadcastStatic ::= broadcast_from$ Primary Ident
	 --	/. 
	 -- String stringValue;
	 -- public void setStringValue(String stringValue){
	 --        this.stringValue = stringValue;
	 -- }
	 -- public String  getStringValue(){
	 --        return stringValue;
  --    }
	 -- 
	 --./
--	 StringLiteralopt ::= %empty | StringLiteral
	
--	AssignOp$AssignOpEqual  ::=    '='
---	AssignOp$AssignOpPlus  ::=    '+='
--	AssignOp$AssignOpMinus  ::=   '-='
--	AssignOp$AssignOpStar   ::= '*='
	
	AssignOp$AssignOp ::= '='$op | '+='$op | '-='$op | '*='$op
--	ScalarOrBlockVar ::= Ident | DataBlock

 --	DataBlock ::= Ident '('$ Indices ')'$
    DataBlock$DataBlock ::= Ident '['$ Indices ']'$
	Indices$$Ident ::= Ident | Indices ','$ Ident
	
    ContiguousDataBlock$ContiguousDataBlock ::= Ident '['$ ContiguousIndexRangeExprList ']'$
	
	RelOp$RelOp  ::= '<'$op | '>'$op | '<='$op | '>='$op  | '=='$op | '!='$op 
	
	RelationalExpression ::= Expression$UnaryExpressionLeft RelOp Expression$UnaryExpressionRight


    Expression ::= Term
	Expression$AddExpr ::= Expression '+' Term
	/.  EnumSet<EType>  typeSet = EnumSet.noneOf(EType.class);
	  public EnumSet<EType> getTypeSet() { return typeSet;}
	  public void addType(EType t){;
         typeSet.add(t);
	  }
	  public boolean hasType(EType t){
	  return typeSet.contains(t);
	  }
	 ./
	 
	Expression$SubtractExpr ::= Expression '-' Term
	/.  EnumSet<EType>  typeSet = EnumSet.noneOf(EType.class);;
	  public EnumSet<EType> getTypeSet() { return typeSet;}
	  public void addType(EType t){;
         typeSet.add(t);
	  }
	  public boolean hasType(EType t){
	  return typeSet.contains(t);
	  }
	 ./

	
    Term ::= ExponentExpression
	Term$StarExpr ::= Term '*'$ ExponentExpression
	/.  EnumSet<EType>  typeSet = EnumSet.noneOf(EType.class);;
	  public EnumSet<EType> getTypeSet() { return typeSet;}
	  public void addType(EType t){;
         typeSet.add(t);
	  }
	  public boolean hasType(EType t){
	  return typeSet.contains(t);
	  }
	 ./
	Term$DivExpr ::= Term '/'$ ExponentExpression
	/.  EnumSet<EType>  typeSet = EnumSet.noneOf(EType.class);;
	  public EnumSet<EType> getTypeSet() { return typeSet;}
	  public void addType(EType t){;
         typeSet.add(t);
	  }
	  public boolean hasType(EType t){
	  return typeSet.contains(t);
	  }
	 ./
	Term$TensorExpr ::= Term '^' ExponentExpression
	/.  EnumSet<EType>  typeSet = EnumSet.noneOf(EType.class);;
	  public EnumSet<EType> getTypeSet() { return typeSet;}
	  public void addType(EType t){;
         typeSet.add(t);
	  }
	  public boolean hasType(EType t){
	  return typeSet.contains(t);
	  }
	 ./
	
	ExponentExpression ::= CastExpression
--	ExponentExpression$ExponentExpr ::= CastExpression  '**'  ExponentExpression 
    ExponentExpression$ExponentExpr ::=   ExponentExpression  '**' CastExpression
	/.  EnumSet<EType>  typeSet = EnumSet.noneOf(EType.class);;
	  public EnumSet<EType> getTypeSet() { return typeSet;}
	  public void addType(EType t){;
         typeSet.add(t);
	  }
	  public boolean hasType(EType t){
	  return typeSet.contains(t);
	  }
	 ./
	 
	CastExpression ::= UnaryExpression
	CastExpression$IntCastExpr ::= '('$  int$ ')'$ CastExpression
	/.  EnumSet<EType>  typeSet = EnumSet.noneOf(EType.class);;
	  public EnumSet<EType> getTypeSet() { return typeSet;}
	  public void addType(EType t){;
         typeSet.add(t);
	  }
	  public boolean hasType(EType t){
	  return typeSet.contains(t);
	  }
	 ./
	CastExpression$ScalarCastExpr ::= '('$  scalar$ ')'$ CastExpression
	/.  EnumSet<EType>  typeSet = EnumSet.noneOf(EType.class);;
	  public EnumSet<EType> getTypeSet() { return typeSet;}
	  public void addType(EType t){;
         typeSet.add(t);
	  }
	  public boolean hasType(EType t){
	  return typeSet.contains(t);
	  }
	 ./
    
	UnaryExpression ::= Primary
	UnaryExpression$NegatedUnaryExpr ::= '-'$ Primary
	/.  EnumSet<EType>  typeSet = EnumSet.noneOf(EType.class);;
	  public EnumSet<EType> getTypeSet() { return typeSet;}
	  public void addType(EType t){;
         typeSet.add(t);
	  }
	  public boolean hasType(EType t){
	  return typeSet.contains(t);
	  }
	 ./
	 UnaryExpression$SqrtUnaryExpr ::= 'sqrt'$ Primary
	/.  EnumSet<EType>  typeSet = EnumSet.noneOf(EType.class);;
	  public EnumSet<EType> getTypeSet() { return typeSet;}
	  public void addType(EType t){;
         typeSet.add(t);
	  }
	  public boolean hasType(EType t){
	  return typeSet.contains(t);
	  }
	 ./
	
	Primary$ParenExpr ::= '('$ Expression ')'$
	/.  EnumSet<EType>  typeSet = EnumSet.noneOf(EType.class);
	  public EnumSet<EType> getTypeSet() { return typeSet;}
	  public void addType(EType t){
         typeSet.add(t);
	  }
	  public boolean hasType(EType t){
	  return typeSet.contains(t);
	  }
	   public void addType(EnumSet<EType> t){
	     typeSet.addAll(t);
	  }
	 ./

		Primary$IntLitExpr ::= INTLIT
		/.  EnumSet<EType>  typeSet = EnumSet.noneOf(EType.class);
	  public EnumSet<EType> getTypeSet() { return typeSet;}
	  public void addType(EType t){;
         typeSet.add(t);
	  }
	  public boolean hasType(EType t){
	  return typeSet.contains(t);
	  }
	 ./
	Primary$DoubleLitExpr ::= DOUBLELIT
		/.  EnumSet<EType>  typeSet = EnumSet.noneOf(EType.class);
	  public EnumSet<EType> getTypeSet() { return typeSet;}
	  public void addType(EType t){;
         typeSet.add(t);
	  }
	  public boolean hasType(EType t){
	  return typeSet.contains(t);
	  }
	 ./
	 
	Primary$IdentExpr  ::= Ident
		/.  EnumSet<EType>  typeSet = EnumSet.noneOf(EType.class);
	  public EnumSet<EType> getTypeSet() { return typeSet;}
	  public void addType(EType t){;
         typeSet.add(t);
	  }
	  public boolean hasType(EType t){
	  return typeSet.contains(t);
	  }
	 
	  IDec dec;
	  public void setDec(IDec dec) { this.dec = dec; }
	  public IDec getDec() { return dec; }
	  public boolean equals(Object obj){
	       if (!(obj instanceof IdentExpr)) 
		            return false;
	        return  obj == null? false : this.toString().equals(obj.toString());
	  }
//	  private static final long serialVersionUID = -4338743197305594251L;
	  public int hashCode(){
	       return this.toString().hashCode();
	  }
	  public String getName(){
	       return toString().toLowerCase();
	  }
	 ./
	Primary$DataBlockExpr ::= DataBlock
		/.  EnumSet<EType>  typeSet;
	  public EnumSet<EType> getTypeSet() { return typeSet;}
	  public void addType(EType t){
	  if (typeSet == null){ 
	     typeSet = EnumSet.of(t);
		 }
	     else typeSet.add(t);
	  }
	  public boolean hasType(EType t){
	  return typeSet.contains(t);
	  }
	 ./
	 Primary$ContiguousDataBlockExpr ::= ContiguousDataBlock
		/.  EnumSet<EType>  typeSet;
	  public EnumSet<EType> getTypeSet() { return typeSet;}
	  public void addType(EType t){
	  if (typeSet == null){ 
	     typeSet = EnumSet.of(t);
		 }
	     else typeSet.add(t);
	  }
	  public boolean hasType(EType t){
	  return typeSet.contains(t);
	  }
	 ./
    Primary$StringLitExpr ::= StringLiteral
	/.  EnumSet<EType>  typeSet;
	  public EnumSet<EType> getTypeSet() { return typeSet;}
	  public void addType(EType t){
	  if (typeSet == null){ 
	     typeSet = EnumSet.of(t);
		 }
	     else typeSet.add(t);
	  }
	  public boolean hasType(EType t){
	  return typeSet.contains(t);
	  }
	 ./
	
	StringLiteral ::= STRINGLIT
	/. 
	  String stringValue;
	  public void setStringValue(String stringValue){
	         this.stringValue = stringValue;
	  }
	  public String  getStringValue(){
	         return stringValue;
      }
	  
	 ./
	
	Ident ::= IDENTIFIER
	/.
	  IDec dec;
	  public void setDec(IDec dec) { this.dec = dec; }
	  public IDec getDec() { return dec; }
      public boolean equals(Object obj){
	       
	       if (!(obj instanceof Ident)) return false;
	       return  obj == null? false : (getIDENTIFIER().toString().equalsIgnoreCase(((Ident)obj).getIDENTIFIER().toString()));
	  }

	  public String getName(){
	       return toString().toLowerCase();
	  }
	 ./
	 
	%End
		
	%Headers

/.
  

	 ./
	 
	%End
		
	%Headers

/.
  

